# Tích hợp vào host app

## Dependency và build flag

Package trong repo không đặt `publish_to`, cho phép publish lên pub.dev. Cấu hình này không xác nhận version đã được publish; khi dùng dependency hosted, kiểm tra version thực tế trên pub.dev. Với dependency path hoặc Git, dùng đúng path/source/ref từ `pubspec.yaml` của host. Ví dụ host nằm cạnh thư mục package:

```yaml
dependencies:
  flutter_qa_inspector:
    path: ../flutter_qa_inspector
    # hoặc git: { url: <repo>, path: flutter_qa_inspector, ref: <tag/sha> }
```

Contract `0.10.0`: Dart `>=3.4.0 <4.0.0`, Flutter `>=3.29.0`. Package tự kéo `flutter_bloc ^9.1.1`, `bloc ^9.2.0` (`MultiBlocObserver`), `dio ^5.2.0` (từ `0.10.0`, cho `BugInspectorDioInterceptor`, pure Dart), `cupertino_icons ^1.0.8` (font `CupertinoIcons` của form báo lỗi, JSON tree, lịch sử API), `archive ^4.0.0` (ZIP), `share_plus >=12.0.0 <14.0.0` (share sheet) và `package_info_plus >=8.3.0 <11.0.0` (app version ở cuối toolbar chọn); host không cần khai báo thêm chỉ để tích hợp. Nếu host đã pin/override `dio`, `share_plus`, `package_info_plus` hoặc `archive`, kiểm tra version nằm trong range trên (host Dio `<5.2.0` cần nâng lên trước); không nâng dependency khác của host chỉ để khớp đoạn YAML. Host đã có `archive` chỉ để dùng cho bản copy form report cũ thì có thể bỏ. Icon của report hiện thành ô vuông nghĩa là host đang dùng ref cũ chưa khai báo `cupertino_icons`: nâng ref thư viện thay vì thêm `cupertino_icons` vào host; host chỉ khai báo nó như workaround cho thư viện thì có thể bỏ sau khi nâng ref (giữ nếu app tự dùng `CupertinoIcons`).

`share_plus` và `package_info_plus` là plugin: native code của chúng có trong mọi build của host, kể cả production; `PackageInfo.fromPlatform()` chỉ được gọi bởi host đang bật. Khi host chỉ mở form qua facade, nhánh inspector/form không được gọi khi thiếu define. Báo rõ điểm này nếu host nhạy cảm với kích thước binary hoặc danh sách plugin.

Đối chiếu version trong lockfile với native toolchain trước khi build:

- `share_plus 12.0.0`: iOS 12+, macOS 10.14+; Android cần Java 17, Kotlin 2.2.0, AGP 8.12.1+, Gradle 8.13+.
- `share_plus 13.3.1`: Dart 3.10+, Flutter 3.38.1+, iOS 13+, macOS 10.15+; yêu cầu Android như trên. Pub kiểm tra SDK khi resolve, không tự nâng deployment target native của host.
- `package_info_plus 10.x`: Dart 3.10+, Flutter 3.38.1+, iOS 13+, macOS 10.15+; toolchain cũ hơn resolve 8.3/9.x.
- Share mặc định chỉ đính kèm ZIP, không cần quyền thư viện ảnh. Flow tùy chỉnh gửi ảnh và có action **Save Image** trên iOS mới cần `NSPhotoLibraryAddUsageDescription` trong `ios/Runner/Info.plist` của host. Form đã đặt `sharePositionOrigin` cho popover trên iPad.
- Linux không share file qua plugin; dùng `share:` riêng nếu cần gửi ZIP. Web tùy browser có thể share file hoặc download.

Nguồn yêu cầu theo version: [12.0.0](https://pub.dev/packages/share_plus/versions/12.0.0), [13.3.1](https://pub.dev/packages/share_plus/versions/13.3.1). Với version khác trong range, đọc README/native config đúng bản resolve thay vì áp dụng mức tối thiểu của bản khác.

```sh
flutter pub get
flutter run --dart-define=FLUTTER_QA_INSPECTOR=true
flutter build ipa --dart-define=FLUTTER_QA_INSPECTOR=true

# Tùy chọn: hiện branch của build ở cuối toolbar chọn.
flutter build apk --dart-define=FLUTTER_QA_INSPECTOR=true \
  --dart-define=FLUTTER_QA_INSPECTOR_BRANCH="$(git rev-parse --abbrev-ref HEAD)"
```

Build info: khi đang chọn, phần cuối toolbar (`BugInspector.buildInfoKey`) hiện **Version** `version (buildNumber)` đọc bằng `package_info_plus` (chỉ `version` khi build number rỗng hoặc trùng) và **Branch** = `BugInspector.branchFromEnvironment` (giá trị `FLUTTER_QA_INSPECTOR_BRANCH`, đã trim). Dòng nào thiếu giá trị thì ẩn; thiếu cả hai thì ẩn cả phần. Trên CI thường checkout detached `HEAD`, nên truyền biến branch của CI (ví dụ `$GITHUB_REF_NAME`, `$CI_COMMIT_REF_NAME`) thay vì `git rev-parse`. Facade dùng mặc định; host tùy chỉnh có `branch:` (mặc định define) và `showBuildInfo:` (mặc định `true`). Đây chỉ là hiển thị: version/branch **không** nằm trong `BugWidgetSelection`, `inspector.json` hay ZIP.

Lệnh IPA là ví dụ artifact QA khi project có target iOS. Dùng đúng flavor, entrypoint và Flutter/FVM runner sẵn có của host. Define là compile-time: sau khi đổi cần chạy/build lại, hot reload không đổi nó. Với VS Code, thêm define vào `toolArgs` của configuration QA, không đưa vào configuration production.

## Tích hợp nhanh (mặc định)

Dùng cách này khi host chỉ cần form báo lỗi có sẵn: chụp ảnh, vẽ khung, mô tả, chia sẻ một ZIP chứa PNG và dữ liệu report. Không tạo file wrapper/form riêng trong host.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_qa_inspector/flutter_qa_inspector.dart';

void main() {
  // Một lần, trước bootstrap tạo BLoC/Cubit. Giữ Bloc.observer đang có.
  FlutterQaInspector.install();
  runApp(const App());
}

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) => MaterialApp(
        // Builder đã bọc widget khác: (context, child) =>
        //     Existing(child: FlutterQaInspector.wrap(child: child!)).
        builder: FlutterQaInspector.builder,
        home: const BugInspectablePage(
          id: 'home',
          sourceFile: 'lib/main.dart',
          child: Scaffold(body: Center(child: Text('QA example'))),
        ),
      );
}
```

- `FlutterQaInspector.install({stateRecorder, networkRecorder})`: thiếu define thì không làm gì. Có define thì đặt `Bloc.observer = MultiBlocObserver([observer cũ, BugInspectorBlocObserver])` và tạo `BugNetworkRecorder` một lần; gọi lại không cài thêm. `FlutterQaInspector.recorder`/`.networkRecorder` là các recorder đó. Gọi sau khi BLoC/Cubit đã tạo thì timeline thiếu các record trước đó.
- `FlutterQaInspector.wrap(child:, enabled:, stateRecorder:, networkRecorder:, strings:, captureScreenshot:, share:)`: thiếu define thì trả nguyên `child`. Có define thì dựng `BugInspector` với các recorder của `install` (hoặc `stateRecorder`/`networkRecorder` truyền vào), mỗi selection chụp ảnh rồi `BugReportPage.open` trên root navigator; launcher ẩn tới khi form đóng. `FlutterQaInspector.builder` là `wrap` với mặc định.
- `strings`: `BugReportStringsBuilder` trả `BugReportStrings` cho cả thanh công cụ (`selectionHint`, `pageButtonLabel`), form và trang vẽ. Mặc định `BugReportStrings.of(context)`: `vi` khi locale tiếng Việt, còn lại `en`. Host có l10n riêng thì map từ hệ đó, ví dụ `strings: (context) => BugReportStrings.en.copyWith(title: S.of(context).bugReportTitle)`; không thêm chuỗi viết cứng vào widget của host.
- `share`: `BugReportShare` (`Future<ShareResult> Function(ShareParams)`), mặc định `SharePlus.instance.share`. Dùng để upload/tạo ticket từ `params.files!.single` (một ZIP, MIME `application/zip`, ảnh tùy chọn nằm ở `screenshot.png` bên trong) và `params.text`; trả `ShareResultStatus.dismissed` để giữ form, trạng thái khác để đóng; lỗi ném ra hiện dialog. Package export lại `ShareParams`, `ShareResult`, `ShareResultStatus`, `XFile`. Callback cũ đọc PNG tại `params.files[0]` phải chuyển sang đọc ZIP và extract ảnh nếu cần; không còn attachment PNG riêng. Android dùng một attachment để tránh app share/download chỉ nhận file đầu hoặc không hỗ trợ trộn PNG + ZIP. App đích vẫn cần hỗ trợ ZIP.
- Route: `BugInspectablePage.route(settings:, child:, sourceFile:)` trong `onGenerateRoute` biến mỗi route có tên thành page chọn được, xem [widget-page.md](widget-page.md).
- `BugReportPage.routeName` là `/qa-bug-report`. Nếu host log/analytics route hoặc có route guard theo tên, loại trừ route này.

Host đã có bản copy `BugReportPage`, `BugReportBundle`, `ScreenshotAnnotationPage` từ example cũ (ví dụ trong `lib/utils/debug/`) sẽ lỗi `ambiguous_import` khi nâng lên `0.8.0`: xóa các file đó, thay wrapper bằng `install`/`wrap`, đổi marker route tự viết sang `BugInspectablePage.route`, và chỉ giữ map `strings` nếu host muốn dùng l10n riêng.

## Record API call (Dio)

Chỉ hỗ trợ app dùng Dio. Tìm nơi host tạo `Dio` (DI/GetIt module, API client, repository); thêm interceptor vào **từng** client cần record, giữ nguyên `BaseOptions`, adapter, interceptor và error handling đang có:

```dart
final dio = Dio(BaseOptions(baseUrl: baseUrl)); // client sẵn có của host
// ... các interceptor sẵn có (auth, logging, retry)
if (BugInspector.enabledFromEnvironment) {
  // Cuối cùng: thấy request đúng như gửi, kể cả header auth (đã redact).
  dio.interceptors.add(const BugInspectorDioInterceptor());
}
```

- Không truyền `recorder:` thì interceptor đọc `FlutterQaInspector.networkRecorder` ở mỗi request, nên client tạo trước hay sau `install()` đều được; call trước `install()` không được ghi. Host tùy chỉnh: tạo một `BugNetworkRecorder`, truyền cho `BugInspectorDioInterceptor(recorder: ...)` và `BugInspector(networkRecorder: ...)`; không tạo recorder trong `build`.
- Dữ liệu nhạy cảm: mặc định redact header auth/cookie/API key và field `password`, `token`, `accessToken`, `refreshToken`, `apiKey`, `otp`, `pin`... trong JSON/form/query. Khi app có field riêng (số giấy tờ, số tài khoản, địa chỉ...), cấu hình qua `install`: `FlutterQaInspector.install(networkRecorder: BugNetworkRecorder(redactedFields: {...BugNetworkRecorder.defaultRedactedFields, 'idNumber'}))`. Endpoint mà body không nên vào report thì loại bằng `filter: (options) => !options.path.startsWith('/kyc')`. Body text thuần không được redact.
- Giới hạn chỉnh được: `maxRecords` (100, số call giữ trong RAM và hiện ở lịch sử API), `maxReportRecords` (10, số call mới nhất đưa vào mỗi bug report/ZIP; `0` = không gửi call), `maxBodyLength` (16384 ký tự; `0` chỉ giữ size). Response lớn hơn `maxBodyLength` bị cắt thành text: report hiện body đó dạng text thay vì cây JSON. Nếu host cần xem response lớn (list dài), tăng `maxBodyLength` qua `install(networkRecorder:)` và cân nhắc kích thước `inspector.json`. Host tùy chỉnh có `networkHistoryWindow` (mặc định `null` = mọi call đang giữ).
- Thứ tự interceptor: Dio chạy theo thứ tự add cho cả request, response và error. Interceptor đứng trước mà trả lời trong `onRequest` (cache) thì call không được ghi; resolve lỗi trong `onError` (retry) thì record là `pending`. Không đổi thứ tự interceptor của host chỉ để record nếu điều đó đổi hành vi app; nêu giới hạn này.
- Tester xem lịch sử call bằng nút **Inspect network** trên toolbar chọn (không cần thêm UI). Menu QA riêng mở được bằng `BugNetworkHistoryPage.open(context, recorder: FlutterQaInspector.networkRecorder!)` khi recorder khác `null`, gate bằng `BugInspector.enabledFromEnvironment`. Nếu host log/guard route theo tên, loại trừ `/qa-network-history` như `/qa-bug-report`.
- Interceptor không sửa/hủy request; chỉ thêm `BugInspectorDioInterceptor.extraKey` vào `RequestOptions.extra` (giá trị là string id).

## Host tùy chỉnh và timeline

Dùng `BugInspector` trực tiếp khi host cần form/luồng gửi riêng mà `share:` không đáp ứng. Ví dụ standalone dưới đây minh họa public API. Khi ghép vào app thật, giữ bootstrap, theme, localization, routes và providers đang có; chỉ thêm observer/host vào đúng điểm. `debugPrint` ở đây chỉ để xem payload demo, app thật nối callback với flow báo lỗi của mình, hoặc gọi `BugReportPage.open(widgetContext, selection:, screenshot:, strings:, share:)` để dùng lại form có sẵn.

```dart
import 'dart:convert';

import 'package:bloc/bloc.dart';
import 'package:flutter/material.dart';
import 'package:flutter_qa_inspector/flutter_qa_inspector.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();

  BugStateRecorder? recorder;
  if (BugInspector.enabledFromEnvironment) {
    // Cài một lần, trước bootstrap tạo BLoC/Cubit của app.
    recorder = BugStateRecorder();
    Bloc.observer = MultiBlocObserver(
      observers: [
        Bloc.observer,
        BugInspectorBlocObserver(recorder: recorder),
      ],
    );
  }

  runApp(
    MaterialApp(
      builder: (context, child) => BugInspector(
        stateRecorder: recorder,
        onWidgetSelected: (widgetContext, selection) {
          // Thay log demo bằng flow báo lỗi hiện có của host.
          debugPrint(jsonEncode(selection.toJson()));
        },
        // child giữ Navigator/Router của MaterialApp.
        child: child ?? const SizedBox.shrink(),
      ),
      home: const BugInspectablePage(
        id: 'home',
        sourceFile: 'lib/main.dart',
        child: Scaffold(body: Center(child: Text('QA example'))),
      ),
    ),
  );
}
```

`MaterialApp.router` cũng đặt host trong `builder` và giữ nguyên `routerConfig` đang có. Nếu builder cũ đã bọc child, ghép inspector quanh nội dung đó, giữ các ancestor/context mà app cần. Không thay `child` bằng page cố định; không tạo host riêng cho mỗi marker.

Recorder không bắt buộc cho snapshot: `stateRecorder: null` cho `stateHistory` rỗng nhưng `BugBlocScope` và `BugInspectableWidget` vẫn capture lúc chọn. Khi cần history, dùng cùng instance recorder ở host và observer; không tạo recorder trong `build`. Tương tự, `networkRecorder: null` cho `network` rỗng; khi cần API call, truyền cùng `BugNetworkRecorder` cho host và `BugInspectorDioInterceptor`, xem [Record API call (Dio)](#record-api-call-dio).

## Menu QA, ownership và options

- Mặc định host có launcher nổi. Chỉ đặt `showLauncher: false` khi app đã có lối bật inspector khác; từ context dưới host gọi `BugInspector.maybeModeCubitOf(context)?.enable()`. Có thể dùng accessor nullable để ẩn menu khi inspector không có.
- Không truyền `modeCubit`: host tự tạo/close. Nếu truyền một `InspectModeCubit` có sẵn, app sở hữu và close nó; dùng cùng instance cho host và menu.
- `enabled` mặc định `true` nhưng vẫn phụ thuộc compile-time define. Nếu dùng `enabled: false` theo flavor, quyết định trước `runApp` và giữ ổn định; đổi lúc app đang chạy dựng lại app content, mất route stack/state. Điều khiển mode/launcher cho thay đổi runtime.
- `disableModeOnSelection` mặc định `true`: mode tắt trước callback. Nếu đặt `false`, tắt mode bằng accessor trước khi mở form hoặc chụp ảnh, nếu không overlay còn chặn tap và ảnh còn border.
- `selectionTrigger` mặc định `BugSelectionTrigger.tapUp`; `tapDown` chọn ngay khi đặt ngón tay, kể cả trước khi kéo.
- `historyWindow` mặc định 30 giây; `BugStateRecorder(maxRecords: ...)` kiểm soát giới hạn queue. Tăng cửa sổ không khôi phục các record đã bị queue loại.
- Có thể chỉnh `floatingAlignment`, `selectionHint`, `pageButtonLabel`, `showPageButton`, `selectPageOnEmptyTap`, `showBuildInfo`, `branch` và border qua host. `strings` (`BugReportStrings`) cho text của nút **Inspect network**, màn lịch sử API và nhãn build info (`buildVersionLabel`, `buildBranchLabel`); nút này chỉ hiện khi truyền `networkRecorder`. Đưa các chuỗi tùy chỉnh theo hệ localization của app.

Callback nhận context của marker, thuận tiện tìm Navigator chứa widget. Khi mở báo lỗi toàn app, dùng root navigator nếu phù hợp với routing của host. Sau `await`, kiểm tra `widgetContext.mounted`. Nếu cần ảnh, [chụp trước khi mở form](screenshots.md), không tự chụp form đã mở.

`BugWidgetSelectedCallback` trả `FutureOr<void>`. Khi mở report async, return future của route (hoặc `await Navigator.push` trong callback async) cho tới khi form đóng; host ẩn launcher trong thời gian future còn chạy. Nếu gọi async mà bỏ future rồi return ngay, launcher vẫn có thể che report.

## Production và kiểm tra

Build production không truyền `FLUTTER_QA_INSPECTOR=true` (hoặc truyền `false`). `FlutterQaInspector.install`/`wrap` đã tự kiểm tra hằng compile-time. Với host tùy chỉnh, giữ recorder/observer, Dio interceptor và các phần QA do app tạo trong nhánh `BugInspector.enabledFromEnvironment` nếu muốn compiler bỏ chúng. Interceptor được add ngoài nhánh vẫn không ghi gì ở production, chỉ chuyển tiếp call. Wrapper không chặn được việc evaluate đối số của app: `BugBlocScope(bloc: context.read<T>())` vẫn chạy `read` ở production, nên ưu tiên `.lazy`.

`BugReportPage`/`BugReportBundle` dùng trực tiếp vẫn dựng form/đóng gói ZIP khi thiếu define; gate lối mở riêng bằng `BugInspector.enabledFromEnvironment`. Không dùng số đo binary trước `0.8.0` làm bằng chứng kích thước hiện tại sau khi thêm dependency plugin.

Với source package trong repo, chạy các kiểm tra sau từ thư mục `flutter_qa_inspector/` khi cần verify thay đổi code package, không phải từ root chứa `skills/`:

```sh
flutter analyze
flutter test
flutter test --dart-define=FLUTTER_QA_INSPECTOR=true
```

Hai lệnh test chạy các nhóm build mode khác nhau và skip nhóm còn lại. Với tích hợp chỉ ở host app, ưu tiên checks của host và các test ảnh hưởng trực tiếp.

Nguồn: [main example](../../../flutter_qa_inspector/example/lib/main.dart), [app builder](../../../flutter_qa_inspector/example/lib/app.dart), [FlutterQaInspector](../../../flutter_qa_inspector/lib/src/flutter_qa_inspector_setup.dart), [BugReportPage](../../../flutter_qa_inspector/lib/src/report/bug_report_page.dart), [BugReportStrings](../../../flutter_qa_inspector/lib/src/report/bug_report_strings.dart), [host API](../../../flutter_qa_inspector/lib/src/bug_inspector.dart), [Dio interceptor](../../../flutter_qa_inspector/lib/src/bug_network_recorder.dart), [Dio trong example](../../../flutter_qa_inspector/example/lib/demo_api.dart), [API thật + recorder tùy chỉnh](../../../flutter_qa_inspector/example/lib/jsonplaceholder_api.dart).
