# Tự Tạo Và Triển Khai Theme Trong Flutter

## Mục Lục
1. [Giới Thiệu Về Kiến Trúc Theme](#giới-thiệu-về-kiến-trúc-theme)
2. [Cấu Trúc Cơ Bản Của Một Theme](#cấu-trúc-cơ-bản-của-một-theme)
3. [Tạo Theme Từ Đầu](#tạo-theme-từ-đầu)
4. [Kế Thừa Và Mở Rộng Theme](#kế-thừa-và-mở-rộng-theme)
5. [Tích Hợp Với Ứng Dụng](#tích-hợp-với-ứng-dụng)
6. [Tối Ưu Hiệu Suất](#tối-ưu-hiệu-suất)
7. [Ví Dụ Đầy Đủ](#ví-dụ-đầy-đủ)

## Giới Thiệu Về Kiến Trúc Theme

TDesign Flutter sử dụng mô hình InheritedWidget để quản lý theme. Dưới đây là các thành phần chính:

1. **TDTheme**: Lớp chính quản lý theme
2. **TDThemeData**: Chứa tất cả các thuộc tính theme
3. **TDThemeConfig**: Cấu hình chung cho theme

## Cấu Trúc Cơ Bản Của Một Theme

Một theme trong TDesign Flutter thường bao gồm:

```dart
class MyCustomTheme {
  // Màu sắc
  final Color primaryColor;
  final Color secondaryColor;
  
  // Typography
  final TextStyle heading1;
  final TextStyle bodyText;
  
  // Khoảng cách
  final double spacingSmall;
  final double spacingMedium;
  final double spacingLarge;
  
  // Border radius
  final double borderRadiusSmall;
  final double borderRadiusMedium;
  
  // Shadows
  final List<BoxShadow> shadowSmall;
  final List<BoxShadow> shadowLarge;
  
  // Animation
  final Duration animationDuration;
  
  // Constructor
  const MyCustomTheme({
    required this.primaryColor,
    required this.secondaryColor,
    required this.heading1,
    required this.bodyText,
    this.spacingSmall = 8.0,
    this.spacingMedium = 16.0,
    this.spacingLarge = 24.0,
    this.borderRadiusSmall = 4.0,
    this.borderRadiusMedium = 8.0,
    List<BoxShadow>? shadowSmall,
    List<BoxShadow>? shadowLarge,
    Duration? animationDuration,
  }) : shadowSmall = shadowSmall ?? _defaultShadowSmall,
       shadowLarge = shadowLarge ?? _defaultShadowLarge,
       animationDuration = animationDuration ?? const Duration(milliseconds: 200);
  
  // Giá trị mặc định cho shadow
  static final _defaultShadowSmall = [
    BoxShadow(
      color: Colors.black.withOpacity(0.1),
      blurRadius: 2,
      offset: const Offset(0, 1),
    ),
  ];
  
  static final _defaultShadowLarge = [
    BoxShadow(
      color: Colors.black.withOpacity(0.15),
      blurRadius: 8,
      offset: const Offset(0, 4),
    ),
  ];
  
  // Copy với các giá trị mới
  MyCustomTheme copyWith({
    Color? primaryColor,
    Color? secondaryColor,
    TextStyle? heading1,
    TextStyle? bodyText,
    double? spacingSmall,
    double? spacingMedium,
    double? spacingLarge,
    double? borderRadiusSmall,
    double? borderRadiusMedium,
    List<BoxShadow>? shadowSmall,
    List<BoxShadow>? shadowLarge,
    Duration? animationDuration,
  }) {
    return MyCustomTheme(
      primaryColor: primaryColor ?? this.primaryColor,
      secondaryColor: secondaryColor ?? this.secondaryColor,
      heading1: heading1 ?? this.heading1,
      bodyText: bodyText ?? this.bodyText,
      spacingSmall: spacingSmall ?? this.spacingSmall,
      spacingMedium: spacingMedium ?? this.spacingMedium,
      spacingLarge: spacingLarge ?? this.spacingLarge,
      borderRadiusSmall: borderRadiusSmall ?? this.borderRadiusSmall,
      borderRadiusMedium: borderRadiusMedium ?? this.borderRadiusMedium,
      shadowSmall: shadowSmall ?? this.shadowSmall,
      shadowLarge: shadowLarge ?? this.shadowLarge,
      animationDuration: animationDuration ?? this.animationDuration,
    );
  }
}
```

## Tạo Theme Từ Đầu

### 1. Định Nghĩa Theme Data

```dart
class MyAppThemeData {
  // Màu sắc cơ bản
  final Color primaryColor;
  final Color secondaryColor;
  final Color backgroundColor;
  final Color surfaceColor;
  final Color errorColor;
  
  // Màu văn bản
  final Color textPrimary;
  final Color textSecondary;
  
  // Khoảng cách
  final double spacingXS;
  final double spacingS;
  final double spacingM;
  final double spacingL;
  final double spacingXL;
  
  // Border radius
  final double radiusS;
  final double radiusM;
  final double radiusL;
  
  // Typography
  final TextStyle displayLarge;
  final TextStyle displayMedium;
  final TextStyle headlineLarge;
  final TextStyle titleLarge;
  final TextStyle bodyLarge;
  
  // Shadows
  final List<BoxShadow> shadowSmall;
  final List<BoxShadow> shadowMedium;
  final List<BoxShadow> shadowLarge;
  
  // Animation
  final Duration animationDuration;
  
  // Constructor
  const MyAppThemeData({
    required this.primaryColor,
    required this.secondaryColor,
    required this.backgroundColor,
    required this.surfaceColor,
    required this.errorColor,
    required this.textPrimary,
    required this.textSecondary,
    this.spacingXS = 4.0,
    this.spacingS = 8.0,
    this.spacingM = 16.0,
    this.spacingL = 24.0,
    this.spacingXL = 32.0,
    this.radiusS = 4.0,
    this.radiusM = 8.0,
    this.radiusL = 16.0,
    TextStyle? displayLarge,
    TextStyle? displayMedium,
    TextStyle? headlineLarge,
    TextStyle? titleLarge,
    TextStyle? bodyLarge,
    List<BoxShadow>? shadowSmall,
    List<BoxShadow>? shadowMedium,
    List<BoxShadow>? shadowLarge,
    Duration? animationDuration,
  }) : 
    displayLarge = displayLarge ?? const TextStyle(fontSize: 57, fontWeight: FontWeight.w400, height: 1.12, letterSpacing: -0.25),
    displayMedium = displayMedium ?? const TextStyle(fontSize: 45, fontWeight: FontWeight.w400, height: 1.15, letterSpacing: 0),
    headlineLarge = headlineLarge ?? const TextStyle(fontSize: 32, fontWeight: FontWeight.w400, height: 1.25, letterSpacing: 0),
    titleLarge = titleLarge ?? const TextStyle(fontSize: 22, fontWeight: FontWeight.w400, height: 1.27, letterSpacing: 0),
    bodyLarge = bodyLarge ?? const TextStyle(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5, letterSpacing: 0.5),
    shadowSmall = shadowSmall ?? _defaultShadowSmall,
    shadowMedium = shadowMedium ?? _defaultShadowMedium,
    shadowLarge = shadowLarge ?? _defaultShadowLarge,
    animationDuration = animationDuration ?? const Duration(milliseconds: 200);
  
  // Giá trị mặc định cho shadow
  static final _defaultShadowSmall = [
    BoxShadow(
      color: Colors.black.withOpacity(0.05),
      blurRadius: 2,
      offset: const Offset(0, 1),
    ),
  ];
  
  static final _defaultShadowMedium = [
    BoxShadow(
      color: Colors.black.withOpacity(0.1),
      blurRadius: 4,
      offset: const Offset(0, 2),
    ),
  ];
  
  static final _defaultShadowLarge = [
    BoxShadow(
      color: Colors.black.withOpacity(0.15),
      blurRadius: 8,
      offset: const Offset(0, 4),
    ),
  ];
  
  // Tạo bản sao với các giá trị mới
  MyAppThemeData copyWith({
    Color? primaryColor,
    Color? secondaryColor,
    Color? backgroundColor,
    Color? surfaceColor,
    Color? errorColor,
    Color? textPrimary,
    Color? textSecondary,
    double? spacingXS,
    double? spacingS,
    double? spacingM,
    double? spacingL,
    double? spacingXL,
    double? radiusS,
    double? radiusM,
    double? radiusL,
    TextStyle? displayLarge,
    TextStyle? displayMedium,
    TextStyle? headlineLarge,
    TextStyle? titleLarge,
    TextStyle? bodyLarge,
    List<BoxShadow>? shadowSmall,
    List<BoxShadow>? shadowMedium,
    List<BoxShadow>? shadowLarge,
    Duration? animationDuration,
  }) {
    return MyAppThemeData(
      primaryColor: primaryColor ?? this.primaryColor,
      secondaryColor: secondaryColor ?? this.secondaryColor,
      backgroundColor: backgroundColor ?? this.backgroundColor,
      surfaceColor: surfaceColor ?? this.surfaceColor,
      errorColor: errorColor ?? this.errorColor,
      textPrimary: textPrimary ?? this.textPrimary,
      textSecondary: textSecondary ?? this.textSecondary,
      spacingXS: spacingXS ?? this.spacingXS,
      spacingS: spacingS ?? this.spacingS,
      spacingM: spacingM ?? this.spacingM,
      spacingL: spacingL ?? this.spacingL,
      spacingXL: spacingXL ?? this.spacingXL,
      radiusS: radiusS ?? this.radiusS,
      radiusM: radiusM ?? this.radiusM,
      radiusL: radiusL ?? this.radiusL,
      displayLarge: displayLarge ?? this.displayLarge,
      displayMedium: displayMedium ?? this.displayMedium,
      headlineLarge: headlineLarge ?? this.headlineLarge,
      titleLarge: titleLarge ?? this.titleLarge,
      bodyLarge: bodyLarge ?? this.bodyLarge,
      shadowSmall: shadowSmall ?? this.shadowSmall,
      shadowMedium: shadowMedium ?? this.shadowMedium,
      shadowLarge: shadowLarge ?? this.shadowLarge,
      animationDuration: animationDuration ?? this.animationDuration,
    );
  }
  
  // Tạo theme sáng
  static MyAppThemeData light() {
    const primaryColor = Color(0xFF1976D2);
    const secondaryColor = Color(0xFF03DAC6);
    const backgroundColor = Color(0xFFF5F5F5);
    const surfaceColor = Colors.white;
    const errorColor = Color(0xFFB00020);
    
    return MyAppThemeData(
      primaryColor: primaryColor,
      secondaryColor: secondaryColor,
      backgroundColor: backgroundColor,
      surfaceColor: surfaceColor,
      errorColor: errorColor,
      textPrimary: const Color(0xDE000000),
      textSecondary: const Color(0x8A000000),
    );
  }
  
  // Tạo theme tối
  static MyAppThemeData dark() {
    const primaryColor = Color(0xFF90CAF9);
    const secondaryColor = Color(0xFF80CBC4);
    const backgroundColor = Color(0xFF121212);
    const surfaceColor = Color(0xFF1E1E1E);
    const errorColor = Color(0xFFCF6679);
    
    return MyAppThemeData(
      primaryColor: primaryColor,
      secondaryColor: secondaryColor,
      backgroundColor: backgroundColor,
      surfaceColor: surfaceColor,
      errorColor: errorColor,
      textPrimary: Colors.white,
      textSecondary: Colors.white.withOpacity(0.7),
    );
  }
}
```

### 2. Tạo InheritedWidget Cho Theme

```dart
class MyAppTheme extends InheritedWidget {
  final MyAppThemeData data;
  
  const MyAppTheme({
    Key? key,
    required this.data,
    required Widget child,
  }) : super(key: key, child: child);
  
  // Phương thức tĩnh để lấy theme từ context
  static MyAppThemeData of(BuildContext context) {
    final MyAppTheme? result = context.dependOnInheritedWidgetOfExactType<MyAppTheme>();
    assert(result != null, 'No MyAppTheme found in context');
    return result!.data;
  }
  
  @override
  bool updateShouldNotify(MyAppTheme oldWidget) => data != oldWidget.data;
}
```

## Kế Thừa Và Mở Rộng Theme

### 1. Tạo Theme Mới Từ Theme Có Sẵn

```dart
// Tạo theme mới dựa trên theme sáng
final myCustomLightTheme = MyAppThemeData.light().copyWith(
  primaryColor: Colors.purple,
  secondaryColor: Colors.amber,
  // Ghi đè các thuộc tính khác...
);

// Tạo theme mới dựa trên theme tối
final myCustomDarkTheme = MyAppThemeData.dark().copyWith(
  primaryColor: Colors.purple[200],
  secondaryColor: Colors.amber[200],
  // Ghi đè các thuộc tính khác...
);
```

### 2. Mở Rộng Theme Với Extension

```dart
extension MyAppThemeExtensions on ThemeData {
  // Thêm các thuộc tính tùy chỉnh
  Color get successColor => const Color(0xFF4CAF50);
  Color get warningColor => const Color(0xFFFFC107);
  
  // Thêm style cho các widget tùy chỉnh
  TextStyle get customButtonTextStyle => const TextStyle(
    fontSize: 16,
    fontWeight: FontWeight.w600,
    letterSpacing: 0.5,
  );
  
  // Thêm padding/ margin
  EdgeInsets get cardPadding => const EdgeInsets.all(16);
  
  // Thêm border radius
  BorderRadius get cardBorderRadius => BorderRadius.circular(12);
}
```

## Tích Hợp Với Ứng Dụng

### 1. Thiết Lập Theme Trong MaterialApp

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MyAppTheme(
      data: MyAppThemeData.light(), // Hoặc MyAppThemeData.dark()
      child: MaterialApp(
        title: 'My App',
        theme: ThemeData(
          // Material theme configuration
          primarySwatch: Colors.blue,
          // ...
        ),
        home: const HomePage(),
      ),
    );
  }
}
```

### 2. Sử Dụng Theme Trong Widget

```dart
class MyCustomWidget extends StatelessWidget {
  const MyCustomWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final theme = MyAppTheme.of(context);
    
    return Container(
      padding: EdgeInsets.all(theme.spacingM),
      decoration: BoxDecoration(
        color: theme.surfaceColor,
        borderRadius: BorderRadius.circular(theme.radiusM),
        boxShadow: theme.shadowMedium,
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(
            'Tiêu đề',
            style: theme.headlineLarge.copyWith(
              color: theme.textPrimary,
            ),
          ),
          SizedBox(height: theme.spacingS),
          Text(
            'Nội dung chi tiết của widget',
            style: theme.bodyLarge.copyWith(
              color: theme.textSecondary,
            ),
          ),
          SizedBox(height: theme.spacingM),
          ElevatedButton(
            onPressed: () {},
            style: ElevatedButton.styleFrom(
              backgroundColor: theme.primaryColor,
              padding: EdgeInsets.symmetric(
                horizontal: theme.spacingM,
                vertical: theme.spacingS,
              ),
              shape: RoundedRectangleBorder(
                borderRadius: BorderRadius.circular(theme.radiusS),
              ),
            ),
            child: Text(
              'Nhấn vào đây',
              style: theme.bodyLarge.copyWith(
                color: Colors.white,
                fontWeight: FontWeight.w600,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

## Tối Ưu Hiệu Suất

1. **Sử Dụng const Constructor**
   ```dart
   // Tốt
   const MyWidget({Key? key}) : super(key: key);
   
   // Sử dụng
   const MyWidget();
   ```

2. **Tránh Tạo Lại Đối Tượng Trong Build**
   ```dart
   // Không nên
   Widget build(BuildContext context) {
     final theme = MyAppThemeData(/*...*/); // Tạo mới mỗi lần build
     // ...
   }
   
   // Nên
   class _MyWidgetState extends State<MyWidget> {
     late final MyAppThemeData _theme;
     
     @override
     void initState() {
       super.initState();
       _theme = MyAppThemeData(/*...*/); // Chỉ tạo một lần
     }
     
     @override
     Widget build(BuildContext context) {
       // Sử dụng _theme
     }
   }
   ```

3. **Sử Dụng Builder Methods Cho Các Widget Phức Tạp**
   ```dart
   class ComplexWidget extends StatelessWidget {
     const ComplexWidget({Key? key}) : super(key: key);
     
     @override
     Widget build(BuildContext context) {
       return Column(
         children: [
           _buildHeader(),
           _buildContent(),
           _buildFooter(),
         ],
       );
     }
     
     Widget _buildHeader() {
       // Xây dựng header
     }
     
     Widget _buildContent() {
       // Xây dựng nội dung
     }
     
     Widget _buildFooter() {
       // Xây dựng footer
     }
   }
   ```

## Ví Dụ Đầy Đủ

Dưới đây là một ví dụ đầy đủ về cách triển khai một ứng dụng với theme tùy chỉnh:

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return MyAppTheme(
      data: MyAppThemeData.light(),
      child: Builder(
        builder: (context) {
          return MaterialApp(
            title: 'Ứng Dụng Mẫu',
            theme: ThemeData(
              primarySwatch: Colors.blue,
              visualDensity: VisualDensity.adaptivePlatformDensity,
            ),
            home: const HomePage(),
          );
        },
      ),
    );
  }
}

class HomePage extends StatelessWidget {
  const HomePage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    final theme = MyAppTheme.of(context);
    
    return Scaffold(
      appBar: AppBar(
        title: const Text('Trang Chủ'),
        backgroundColor: theme.primaryColor,
      ),
      body: SingleChildScrollView(
        padding: EdgeInsets.all(theme.spacingM),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            _buildCard(
              context,
              title: 'Chào mừng đến với Ứng Dụng',
              content: 'Đây là một ví dụ về cách triển khai theme tùy chỉnh trong Flutter.',
              buttonText: 'Bắt Đầu',
              onPressed: () {},
            ),
            SizedBox(height: theme.spacingL),
            _buildFeatureGrid(context),
          ],
        ),
      ),
    );
  }
  
  Widget _buildCard(
    BuildContext context, {
    required String title,
    required String content,
    required String buttonText,
    required VoidCallback onPressed,
  }) {
    final theme = MyAppTheme.of(context);
    
    return Container(
      padding: EdgeInsets.all(theme.spacingM),
      decoration: BoxDecoration(
        color: theme.surfaceColor,
        borderRadius: BorderRadius.circular(theme.radiusM),
        boxShadow: theme.shadowMedium,
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(
            title,
            style: theme.headlineLarge.copyWith(
              color: theme.textPrimary,
              fontWeight: FontWeight.bold,
            ),
          ),
          SizedBox(height: theme.spacingS),
          Text(
            content,
            style: theme.bodyLarge.copyWith(
              color: theme.textSecondary,
            ),
          ),
          SizedBox(height: theme.spacingM),
          Align(
            alignment: Alignment.centerRight,
            child: ElevatedButton(
              onPressed: onPressed,
              style: ElevatedButton.styleFrom(
                backgroundColor: theme.primaryColor,
                padding: EdgeInsets.symmetric(
                  horizontal: theme.spacingL,
                  vertical: theme.spacingS,
                ),
                shape: RoundedRectangleBorder(
                  borderRadius: BorderRadius.circular(theme.radiusS),
                ),
              ),
              child: Text(
                buttonText,
                style: theme.bodyLarge.copyWith(
                  color: Colors.white,
                  fontWeight: FontWeight.w600,
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
  
  Widget _buildFeatureGrid(BuildContext context) {
    final theme = MyAppTheme.of(context);
    
    final features = [
      _Feature(
        icon: Icons.palette,
        title: 'Tùy Chỉnh Màu Sắc',
        description: 'Dễ dàng tùy chỉnh màu sắc theo ý muốn',
      ),
      _Feature(
        icon: Icons.text_fields,
        title: 'Typography Linh Hoạt',
        description: 'Hỗ trợ đa dạng kiểu chữ',
      ),
      _Feature(
        icon: Icons.phone_android,
        title: 'Đa Nền Tảng',
        description: 'Hoạt động tốt trên mọi thiết bị',
      ),
      _Feature(
        icon: Icons.speed,
        title: 'Hiệu Suất Cao',
        description: 'Được tối ưu cho hiệu suất tốt nhất',
      ),
    ];
    
    return GridView.builder(
      shrinkWrap: true,
      physics: const NeverScrollableScrollPhysics(),
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2,
        crossAxisSpacing: 16,
        mainAxisSpacing: 16,
        childAspectRatio: 1.2,
      ),
      itemCount: features.length,
      itemBuilder: (context, index) {
        final feature = features[index];
        return _buildFeatureItem(context, feature);
      },
    );
  }
  
  Widget _buildFeatureItem(BuildContext context, _Feature feature) {
    final theme = MyAppTheme.of(context);
    
    return Container(
      padding: EdgeInsets.all(theme.spacingM),
      decoration: BoxDecoration(
        color: theme.surfaceColor,
        borderRadius: BorderRadius.circular(theme.radiusM),
        boxShadow: theme.shadowSmall,
      ),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(
            feature.icon,
            size: 32,
            color: theme.primaryColor,
          ),
          SizedBox(height: theme.spacingS),
          Text(
            feature.title,
            style: theme.titleLarge.copyWith(
              color: theme.textPrimary,
              fontWeight: FontWeight.bold,
            ),
            textAlign: TextAlign.center,
          ),
          SizedBox(height: theme.spacingXS),
          Text(
            feature.description,
            style: theme.bodyLarge.copyWith(
              color: theme.textSecondary,
            ),
            textAlign: TextAlign.center,
          ),
        ],
      ),
    );
  }
}

class _Feature {
  final IconData icon;
  final String title;
  final String description;
  
  const _Feature({
    required this.icon,
    required this.title,
    required this.description,
  });
}
```

## Kết Luận

Việc triển khai một hệ thống theme tùy chỉnh trong Flutter giúp bạn kiểm soát tốt hơn giao diện người dùng và đảm bảo tính nhất quán trong toàn bộ ứng dụng. Bằng cách làm theo hướng dẫn này, bạn có thể:

1. Tạo một hệ thống theme linh hoạt và dễ bảo trì
2. Dễ dàng chuyển đổi giữa các theme khác nhau
3. Tái sử dụng các thành phần giao diện
4. Dễ dàng mở rộng và tùy chỉnh

Hãy thử nghiệm và điều chỉnh các giá trị theme để phù hợp với nhu cầu cụ thể của dự án của bạn.
