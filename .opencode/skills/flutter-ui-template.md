# Skill: Best Flutter UI Templates — Sistema de Diseño Completo

> Skill de aprendizaje para arquitectura, estética y reutilización de la app "Best Flutter UI Templates" (mitesh77/Best-Flutter-UI-Templates).

---

## 1. Resumen visual

App tipo **vitrina de UI templates**: elegante, corporativa con personalidad. Usa fondos blancos rotos (`#FEFEFE`), tarjetas con sombras suaves, tipografía WorkSans como voz principal, y acentos de color variables por sección (teal `#54D3C2` en hotel, azul `#00B6F0` en design course, azul oscuro `#2633C5` en fitness). La navegación principal es un **drawer lateral deslizante** con animación tipo "empuje". Cada template interior es una mini-app autocontenida con su propio tema, colores y layout. La sensación general es **limpiay profesional, con micro-interacciones animadas que dan sensación de pulido**.

---

## 2. Archivos de configuración del sistema de diseño

### 2.1 `lib/app_theme.dart` — Tema global

```dart
import 'package:flutter/material.dart';

class AppTheme {
  AppTheme._();

  // ── Paleta neutra ──
  static const Color notWhite = Color(0xFFEDF0F2);
  static const Color nearlyWhite = Color(0xFFFEFEFE);
  static const Color white = Color(0xFFFFFFFF);
  static const Color nearlyBlack = Color(0xFF213333);
  static const Color grey = Color(0xFF3A5160);
  static const Color darkGrey = Color(0xFF313A44);

  // ── Textos ──
  static const Color darkText = Color(0xFF253840);
  static const Color darkerText = Color(0xFF17262A);
  static const Color lightText = Color(0xFF4A6572);
  static const Color deactivatedText = Color(0xFF767676);
  static const Color dismissibleBackground = Color(0xFF364A54);
  static const Color chipBackground = Color(0xFFEEF1F3);
  static const Color spacer = Color(0xFFF2F2F2);

  // ── Tipografía ──
  static const String fontName = 'WorkSans';

  static const TextTheme textTheme = TextTheme(
    headlineMedium: display1,
    headlineSmall: headline,
    titleLarge: title,
    titleSmall: subtitle,
    bodyMedium: body2,
    bodyLarge: body1,
    bodySmall: caption,
  );

  static const TextStyle display1 = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.bold,
    fontSize: 36,
    letterSpacing: 0.4,
    height: 0.9,
    color: darkerText,
  );

  static const TextStyle headline = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.bold,
    fontSize: 24,
    letterSpacing: 0.27,
    color: darkerText,
  );

  static const TextStyle title = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.bold,
    fontSize: 16,
    letterSpacing: 0.18,
    color: darkerText,
  );

  static const TextStyle subtitle = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.w400,
    fontSize: 14,
    letterSpacing: -0.04,
    color: darkText,
  );

  static const TextStyle body2 = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.w400,
    fontSize: 14,
    letterSpacing: 0.2,
    color: darkText,
  );

  static const TextStyle body1 = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.w400,
    fontSize: 16,
    letterSpacing: -0.05,
    color: darkText,
  );

  static const TextStyle caption = TextStyle(
    fontFamily: fontName,
    fontWeight: FontWeight.w400,
    fontSize: 12,
    letterSpacing: 0.2,
    color: lightText,
  );
}
```

### 2.2 `lib/main.dart` — Entry point y MaterialApp

```dart
import 'dart:io';
import 'package:best_flutter_ui_templates/app_theme.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'navigation_home_screen.dart';
import 'package:flutter/foundation.dart' show kIsWeb;

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await SystemChrome.setPreferredOrientations(<DeviceOrientation>[
    DeviceOrientation.portraitUp,
    DeviceOrientation.portraitDown,
  ]).then((_) => runApp(MyApp()));
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    SystemChrome.setSystemUIOverlayStyle(
      SystemUiOverlayStyle(
        statusBarColor: Colors.transparent,
        statusBarIconBrightness: Brightness.dark,
        statusBarBrightness: !kIsWeb && Platform.isAndroid
            ? Brightness.dark
            : Brightness.light,
        systemNavigationBarColor: Colors.white,
        systemNavigationBarDividerColor: Colors.transparent,
        systemNavigationBarIconBrightness: Brightness.dark,
      ),
    );
    return MaterialApp(
      title: 'Flutter UI',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        primarySwatch: Colors.blue,
        textTheme: AppTheme.textTheme,
        platform: TargetPlatform.iOS,
        dividerTheme: DividerThemeData(color: Color(0xFFE0E0E0)),
      ),
      home: NavigationHomeScreen(),
    );
  }
}

class HexColor extends Color {
  HexColor(final String hexColor) : super(_getColorFromHex(hexColor));
  static int _getColorFromHex(String hexColor) {
    hexColor = hexColor.toUpperCase().replaceAll('#', '');
    if (hexColor.length == 6) hexColor = 'FF$hexColor';
    return int.parse(hexColor, radix: 16);
  }
}
```

### 2.3 Temas por feature (patrón a replicar)

Cada UI template define su propio `*_app_theme.dart`. Ejemplo completo del patrón:

```dart
// lib/hotel_booking/hotel_app_theme.dart
class HotelAppTheme {
  static TextTheme _buildTextTheme(TextTheme base) {
    const String fontName = 'WorkSans';
    return base.copyWith(
      displayLarge: base.displayLarge?.copyWith(fontFamily: fontName),
      displayMedium: base.displayMedium?.copyWith(fontFamily: fontName),
      // ... todos los estilos con fontName
    );
  }

  static ThemeData buildLightTheme() {
    final Color primaryColor = HexColor('#54D3C2');
    final Color secondaryColor = HexColor('#54D3C2');
    final ColorScheme colorScheme = const ColorScheme.light().copyWith(
      primary: primaryColor,
      secondary: secondaryColor,
    );
    final ThemeData base = ThemeData.light();
    return base.copyWith(
      primaryColor: primaryColor,
      splashColor: Colors.white24,
      splashFactory: InkRipple.splashFactory,
      canvasColor: Colors.white,
      scaffoldBackgroundColor: const Color(0xFFF6F6F6),
      dividerTheme: DividerThemeData(color: Color(0xFFE0E0E0)),
      buttonTheme: ButtonThemeData(
        colorScheme: colorScheme,
        textTheme: ButtonTextTheme.primary,
      ),
      textTheme: _buildTextTheme(base.textTheme),
      platform: TargetPlatform.iOS,
      colorScheme: colorScheme.copyWith(background: const Color(0xFFFFFFFF)),
    );
  }
}
```

**Las 4 variantes de tema detectadas:**

| UI | Archivo | Color primario | Font | scaffoldBackground |
|---|---|---|---|---|
| Hotel Booking | `hotel_app_theme.dart` | `#54D3C2` (teal) | WorkSans | `#F6F6F6` |
| Design Course | `design_course_app_theme.dart` | `#00B6F0` (azul) | WorkSans | `nearlyWhite` |
| Fitness App | `fitness_app_theme.dart` | `#2633C5` (azul oscuro) | Roboto | `#F2F3F8` |
| Intro Animation | (inline en pantalla) | `#132137` (navy) + `#F7EBE1` (beige) | — | `#F7EBE1` |

**Patrón de uso:** cada pantalla interna se envuelve en `Theme(data: MiAppTheme.buildLightTheme(), child: ...)` para aislar su apariencia.

---

## 3. Componentes reutilizables (código completo)

### 3.1 Botón outline / selectable (Design Course chip)

```dart
Widget buildCategoryChip(String label, bool isSelected, VoidCallback onTap) {
  return Expanded(
    child: Container(
      decoration: BoxDecoration(
        color: isSelected ? DesignCourseAppTheme.nearlyBlue : DesignCourseAppTheme.nearlyWhite,
        borderRadius: const BorderRadius.all(Radius.circular(24.0)),
        border: Border.all(color: DesignCourseAppTheme.nearlyBlue),
      ),
      child: Material(
        color: Colors.transparent,
        child: InkWell(
          splashColor: Colors.white24,
          borderRadius: const BorderRadius.all(Radius.circular(24.0)),
          onTap: onTap,
          child: Padding(
            padding: const EdgeInsets.only(top: 12, bottom: 12, left: 18, right: 18),
            child: Center(
              child: Text(
                label,
                style: TextStyle(
                  fontWeight: FontWeight.w600,
                  fontSize: 12,
                  letterSpacing: 0.27,
                  color: isSelected
                      ? DesignCourseAppTheme.nearlyWhite
                      : DesignCourseAppTheme.nearlyBlue,
                ),
              ),
            ),
          ),
        ),
      ),
    ),
  );
}
```

### 3.2 Tarjeta con fade+slide (patrón universal)

```dart
Widget buildAnimatedCard({
  required AnimationController controller,
  required Animation<double> animation,
  required int index,
  required int totalCount,
  required Widget child,
}) {
  return AnimatedBuilder(
    animation: controller,
    builder: (context, _) {
      return FadeTransition(
        opacity: animation,
        child: Transform(
          transform: Matrix4.translationValues(
            0.0, 50 * (1.0 - animation.value), 0.0,
          ),
          child: child,
        ),
      );
    },
  );
}

// Uso típico:
final Animation<double> animation = Tween<double>(begin: 0.0, end: 1.0).animate(
  CurvedAnimation(
    parent: animationController!,
    curve: Interval((1 / totalCount) * index, 1.0, curve: Curves.fastOutSlowIn),
  ),
);
animationController?.forward();
```

### 3.3 Container con sombra (patrón de tarjeta elevada)

```dart
Container(
  decoration: BoxDecoration(
    borderRadius: const BorderRadius.all(Radius.circular(16.0)),
    boxShadow: <BoxShadow>[
      BoxShadow(
        color: Colors.grey.withOpacity(0.6),
        offset: const Offset(4, 4),
        blurRadius: 16,
      ),
    ],
  ),
  child: ClipRRect(
    borderRadius: const BorderRadius.all(Radius.circular(16.0)),
    child: // contenido
  ),
)
```

### 3.4 AppBar personalizada (patrón de barra superior)

```dart
Widget buildAppBar(String title, {List<Widget>? actions}) {
  return Container(
    decoration: BoxDecoration(
      color: HotelAppTheme.buildLightTheme().colorScheme.background,
      boxShadow: <BoxShadow>[
        BoxShadow(
          color: Colors.grey.withOpacity(0.2),
          offset: const Offset(0, 2),
          blurRadius: 8.0,
        ),
      ],
    ),
    child: Padding(
      padding: EdgeInsets.only(
        top: MediaQuery.of(context).padding.top,
        left: 8,
        right: 8,
      ),
      child: Row(
        children: <Widget>[
          SizedBox(
            width: AppBar().preferredSize.height + 40,
            height: AppBar().preferredSize.height,
            child: Material(
              color: Colors.transparent,
              child: InkWell(
                borderRadius: const BorderRadius.all(Radius.circular(32.0)),
                onTap: () => Navigator.pop(context),
                child: const Padding(
                  padding: EdgeInsets.all(8.0),
                  child: Icon(Icons.arrow_back),
                ),
              ),
            ),
          ),
          Expanded(
            child: Center(
              child: Text(
                title,
                style: const TextStyle(fontWeight: FontWeight.w600, fontSize: 22),
              ),
            ),
          ),
          SizedBox(
            width: AppBar().preferredSize.height + 40,
            height: AppBar().preferredSize.height,
            child: Row(
              mainAxisAlignment: MainAxisAlignment.end,
              children: actions ?? [],
            ),
          ),
        ],
      ),
    ),
  );
}
```

### 3.5 Search bar redondeada con lupa

```dart
Widget buildSearchBar(ThemeData theme) {
  return Padding(
    padding: const EdgeInsets.only(left: 16, right: 16, top: 8, bottom: 8),
    child: Row(
      children: <Widget>[
        Expanded(
          child: Container(
            decoration: BoxDecoration(
              color: theme.colorScheme.background,
              borderRadius: const BorderRadius.all(Radius.circular(38.0)),
              boxShadow: [
                BoxShadow(
                  color: Colors.grey.withOpacity(0.2),
                  offset: const Offset(0, 2),
                  blurRadius: 8.0,
                ),
              ],
            ),
            child: Padding(
              padding: const EdgeInsets.only(left: 16, right: 16, top: 4, bottom: 4),
              child: TextField(
                style: const TextStyle(fontSize: 18),
                cursorColor: theme.primaryColor,
                decoration: const InputDecoration(
                  border: InputBorder.none,
                  hintText: 'Search...',
                ),
              ),
            ),
          ),
        ),
        const SizedBox(width: 8),
        Container(
          decoration: BoxDecoration(
            color: theme.primaryColor,
            borderRadius: const BorderRadius.all(Radius.circular(38.0)),
            boxShadow: [
              BoxShadow(
                color: Colors.grey.withOpacity(0.4),
                offset: const Offset(0, 2),
                blurRadius: 8.0,
              ),
            ],
          ),
          child: Material(
            color: Colors.transparent,
            child: InkWell(
              borderRadius: const BorderRadius.all(Radius.circular(32.0)),
              onTap: () {},
              child: Padding(
                padding: const EdgeInsets.all(16.0),
                child: Icon(Icons.search, size: 20, color: theme.colorScheme.background),
              ),
            ),
          ),
        ),
      ],
    ),
  );
}
```

### 3.6 Bottom Navigation Bar (Fitness App — con clipper curvo)

```dart
// Uso del PhysicalShape con clipper personalizado
PhysicalShape(
  color: FitnessAppTheme.white,
  elevation: 16.0,
  clipper: TabClipper(radius: 38.0),
  child: Column(
    children: [
      SizedBox(
        height: 62,
        child: Row(
          children: List.generate(4, (i) => Expanded(child: TabIcon(...))),
        ),
      ),
      SizedBox(height: MediaQuery.of(context).padding.bottom),
    ],
  ),
)

// Clipper para el arco central
class TabClipper extends CustomClipper<Path> {
  final double radius;
  TabClipper({this.radius = 38.0});

  @override
  Path getClip(Size size) {
    final Path path = Path();
    final double v = radius * 2;
    path.lineTo(0, 0);
    path.arcTo(Rect.fromLTWH(0, 0, radius, radius), _deg(180), _deg(90), false);
    path.arcTo(
      Rect.fromLTWH(((size.width / 2) - v / 2) - radius + v * 0.04, 0, radius, radius),
      _deg(270), _deg(70), false);
    path.arcTo(
      Rect.fromLTWH((size.width / 2) - v / 2, -v / 2, v, v),
      _deg(160), _deg(-140), false);
    path.arcTo(
      Rect.fromLTWH((size.width - ((size.width / 2) - v / 2)) - v * 0.04, 0, radius, radius),
      _deg(200), _deg(70), false);
    path.arcTo(
      Rect.fromLTWH(size.width - radius, 0, radius, radius),
      _deg(270), _deg(90), false);
    path.lineTo(size.width, 0);
    path.lineTo(size.width, size.height);
    path.lineTo(0, size.height);
    path.close();
    return path;
  }

  double _deg(double degree) => (math.pi / 180) * degree;
  @override
  bool shouldReclip(TabClipper oldClipper) => true;
}
```

### 3.7 FAB animado (Intros — botón que muta de circular a "Sign Up")

```dart
Container(
  height: 58,
  width: 58 + (200 * _signUpMoveAnimation.value),
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(8 + 32 * (1 - _signUpMoveAnimation.value)),
    color: Color(0xff132137),
  ),
  child: PageTransitionSwitcher(
    duration: const Duration(milliseconds: 480),
    reverse: _signUpMoveAnimation.value < 0.7,
    transitionBuilder: (child, animation, secondaryAnimation) {
      return SharedAxisTransition(
        fillColor: Colors.transparent,
        child: child,
        animation: animation,
        secondaryAnimation: secondaryAnimation,
        transitionType: SharedAxisTransitionType.vertical,
      );
    },
    child: _signUpMoveAnimation.value > 0.7
        ? InkWell(
            key: const ValueKey('Sign Up'),
            onTap: onNextClick,
            child: Padding(
              padding: const EdgeInsets.only(left: 16.0, right: 16.0),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  const Text('Sign Up', style: TextStyle(color: Colors.white, fontSize: 18)),
                  const Icon(Icons.arrow_forward_rounded, color: Colors.white),
                ],
              ),
            ),
          )
        : InkWell(
            key: const ValueKey('next'),
            onTap: onNextClick,
            child: const Padding(
              padding: EdgeInsets.all(16.0),
              child: Icon(Icons.arrow_forward_ios_rounded, color: Colors.white),
            ),
          ),
  ),
)
```

### 3.8 Page indicator animado (Intros)

```dart
Widget _pageIndicator(double controllerValue) {
  int selected = 0;
  if (controllerValue >= 0.7) selected = 3;
  else if (controllerValue >= 0.5) selected = 2;
  else if (controllerValue >= 0.3) selected = 1;
  else if (controllerValue >= 0.1) selected = 0;

  return Row(
    mainAxisSize: MainAxisSize.min,
    children: List.generate(4, (i) => Padding(
      padding: const EdgeInsets.all(4),
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 480),
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(32),
          color: selected == i ? const Color(0xff132137) : const Color(0xffE3E4E4),
        ),
        width: 10,
        height: 10,
      ),
    )),
  );
}
```

### 3.9 Rating bar con estrellas (Hotel)

```dart
RatingBar(
  initialRating: rating,
  direction: Axis.horizontal,
  allowHalfRating: true,
  itemCount: 5,
  itemSize: 24,
  ratingWidget: RatingWidget(
    full: Icon(Icons.star_rate_rounded, color: primaryColor),
    half: Icon(Icons.star_half_rounded, color: primaryColor),
    empty: Icon(Icons.star_border_rounded, color: primaryColor),
  ),
  itemPadding: EdgeInsets.zero,
  onRatingUpdate: (_) {},
)
```

### 3.10 Time info box (Design Course)

```dart
Widget buildInfoBox(String value, String label, ThemeData theme) {
  return Padding(
    padding: const EdgeInsets.all(8.0),
    child: Container(
      decoration: BoxDecoration(
        color: DesignCourseAppTheme.nearlyWhite,
        borderRadius: const BorderRadius.all(Radius.circular(16.0)),
        boxShadow: [
          BoxShadow(
            color: DesignCourseAppTheme.grey.withOpacity(0.2),
            offset: const Offset(1.1, 1.1),
            blurRadius: 8.0,
          ),
        ],
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 18, vertical: 12),
        child: Column(
          children: [
            Text(value, style: TextStyle(fontWeight: FontWeight.w600, fontSize: 14, color: nearlyBlue)),
            Text(label, style: TextStyle(fontWeight: FontWeight.w200, fontSize: 14, color: grey)),
          ],
        ),
      ),
    ),
  );
}
```

### 3.11 Grid de categorías animado (Home)

```dart
GridView(
  padding: const EdgeInsets.only(top: 0, left: 12, right: 12),
  physics: const BouncingScrollPhysics(),
  scrollDirection: Axis.vertical,
  children: List.generate(items.length, (index) {
    final Animation<double> animation = Tween<double>(begin: 0.0, end: 1.0).animate(
      CurvedAnimation(
        parent: animationController!,
        curve: Interval((1 / items.length) * index, 1.0, curve: Curves.fastOutSlowIn),
      ),
    );
    animationController?.forward();
    return _AnimatedGridTile(animation: animation, controller: animationController, child: /* ... */);
  }),
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,
    mainAxisSpacing: 12.0,
    crossAxisSpacing: 12.0,
    childAspectRatio: 1.5,
  ),
)
```

### 3.12 Drawer user header animado

```dart
Column(
  children: [
    AnimatedBuilder(
      animation: iconAnimationController!,
      builder: (context, _) {
        return ScaleTransition(
          scale: AlwaysStoppedAnimation(1.0 - (iconAnimationController!.value) * 0.2),
          child: RotationTransition(
            turns: AlwaysStoppedAnimation(
              Tween<double>(begin: 0.0, end: 24.0)
                  .animate(CurvedAnimation(parent: iconAnimationController!, curve: Curves.fastOutSlowIn))
                  .value / 360,
            ),
            child: Container(
              height: 120, width: 120,
              decoration: BoxDecoration(
                shape: BoxShape.circle,
                boxShadow: [BoxShadow(color: AppTheme.grey.withOpacity(0.6), offset: const Offset(2.0, 4.0), blurRadius: 8)],
              ),
              child: ClipRRect(borderRadius: BorderRadius.circular(60), child: Image.asset('assets/images/userImage.png')),
            ),
          ),
        );
      },
    ),
    Text('User Name', style: TextStyle(fontWeight: FontWeight.w600, fontSize: 18, color: AppTheme.grey)),
  ],
)
```

---

## 4. Estructura de carpetas recomendada

```
lib/
├── main.dart                          # Entry point, SystemChrome, MaterialApp
├── app_theme.dart                     # Paleta + tipografía global
├── navigation_home_screen.dart        # Drawer host + navegación
├── home_screen.dart                   # Grid de categorías principal
├── model/
│   └── homelist.dart                  # Modelo de lista de pantallas
├── custom_drawer/
│   ├── drawer_user_controller.dart    # Drawer sliding horizontal
│   └── home_drawer.dart               # Contenido del drawer
├── feature_1/                         # Template UI #1
│   ├── feature_1_screen.dart
│   ├── feature_1_app_theme.dart
│   ├── model/
│   │   └── feature_1_data.dart
│   └── components/
│       ├── some_widget.dart
│       └── other_widget.dart
├── feature_2/                         # Template UI #2 (repetir patrón)
│   └── ...
├── feedback_screen.dart               # Pantallas auxiliares
├── help_screen.dart
├── invite_friend_screen.dart
└── ...

assets/
├── fonts/
│   ├── WorkSans-Regular.ttf
│   ├── WorkSans-Medium.ttf
│   ├── WorkSans-SemiBold.ttf
│   ├── WorkSans-Bold.ttf
│   ├── Roboto-Regular.ttf
│   ├── Roboto-Medium.ttf
│   └── Roboto-Bold.ttf
├── images/
│   ├── userImage.png
│   ├── supportIcon.png
│   ├── feedbackImage.png
│   └── helpImage.png
├── feature_1/
│   ├── preview.png
│   └── *.png
└── feature_2/
    └── ...
```

---

## 5. Sistema de espaciado y geometría (constantes inferidas)

| Propiedad | Valor típico | Contexto |
|-----------|-------------|----------|
| **borderRadius tarjetas** | `16.0` | Cards, contenedores principales |
| **borderRadius pequeños** | `4.0` | Botones inline, chips |
| **borderRadius botones** | `24.0`, `32.0`, `38.0` | Outline buttons, FAB, search |
| **borderRadius avatar** | `60.0` | Circular |
| **boxShadow genérico** | `offset(4,4) blur(16) opacity(0.6)` | Tarjetas elevadas |
| **boxShadow sutil** | `offset(0,2) blur(8) opacity(0.2)` | AppBar, search bar |
| **padding horizontal** | `16.0` | Estándar |
| **padding izquierdo secciones** | `18.0` | Títulos de sección |
| **gap entre elementos** | `8.0`, `12.0`, `16.0` | SizedBox |
| **grid spacing** | `12.0` | mainAxisSpacing / crossAxisSpacing |
| **grid aspectRatio** | `1.5` (home), `0.8` (popular) | Tarjetas del grid |
| **alto AppBar** | `AppBar().preferredSize.height` | Siempre dinámico |
| **icon size** | `20`, `24`, `28`, `32` | Según contexto |
| **splashColor** | `Colors.grey.withOpacity(0.2)` o `Colors.white24` | Ripple en InkWell |
| **divider color** | `Color(0xFFE0E0E0)` | Separadores |

---

## 6. Animaciones y microinteracciones (catálogo completo)

| # | Efecto | Técnica | Duración | Curva | Dónde |
|---|--------|---------|----------|-------|-------|
| 1 | **Fade + slide up** (cards aparecen desde abajo) | `FadeTransition` + `Transform.translate(Y: 50*(1-value))` | 2000ms | `Curves.fastOutSlowIn` + `Interval` staggered | Home grid, Hotel list, Design course grid |
| 2 | **Slide horizontal** (cards desde la derecha) | `FadeTransition` + `Transform.translate(X: 100*(1-value))` | 2000ms | `Curves.fastOutSlowIn` + `Interval` | Category horizontal list |
| 3 | **Drawer slide** (empuja content) | `scrollController.animateTo(width)` | 400ms | `Curves.fastOutSlowIn` | DrawerUserController |
| 4 | **Avatar pulse + rotate** | `ScaleTransition(1 - v*0.2)` + `RotationTransition(v/360)` | sincronizado con drawer | `Curves.fastOutSlowIn` | HomeDrawer header |
| 5 | **Ítem activo del drawer** | `Transform.translate` animado + `Container` azul 0.2 opacidad | sincronizado con drawer | `Curves.fastOutSlowIn` | HomeDrawer inkwell |
| 6 | **Menu icon morph** (arrow↔menu) | `AnimatedIcon(AnimatedIcons.arrow_menu)` con `AnimationController` | 400ms | — | DrawerUserController |
| 7 | **Bottom tab icon scale + dots** | `ScaleTransition(0.88→1.0)` + 3 `Positioned` dots con `ScaleTransition` staggered | 400ms | `Curves.fastOutSlowIn` con `Interval` | BottomBarView > TabIcons |
| 8 | **Bottom bar clipper animado** | `PhysicalShape` + `TabClipper` con `radius` animado via `Tween` | 1000ms | `Curves.fastOutSlowIn` | BottomBarView |
| 9 | **FAB morph** (circular → rect + "Sign Up") | `PageTransitionSwitcher` + `SharedAxisTransition` + `Tween<double>` anima width y borderRadius | 480ms | `Curves.fastOutSlowIn` con `Interval` | CenterNextButton (Intro) |
| 10 | **Page indicator dots** | `AnimatedContainer` cambia color según `_selectedIndex` | 480ms | — | CenterNextButton |
| 11 | **SlideTransition en intro views** | `Tween<Offset>(begin: Offset(0,0), end: Offset(0,-1))` + `SlideTransition` | 8s total (20% cada step) | `Curves.fastOutSlowIn` | SplashView, RelaxView, etc. |
| 12 | **TopBackSkip animado** | `Tween<Offset>` para slide desde arriba y skip hacia la derecha | 20% del controller | `Curves.fastOutSlowIn` | TopBackSkipView |
| 13 | **AnimatedOpacity secuencial** (staggered fade de info) | 3x `AnimatedOpacity` con delays de 200ms cada uno | 500ms | — | CourseInfoScreen |
| 14 | **ScaleTransition FAB favorito** | `ScaleTransition` con `CurvedAnimation` | 1000ms | `Curves.fastOutSlowIn` | CourseInfoScreen (floating heart) |
| 15 | **Fade + slide HomeGrid** | `FadeTransition` + `Matrix4.translationValues(0, 50*(1-value), 0)` | 2000ms | `Curves.fastOutSlowIn` + `Interval` | HomeListView |

### Patrón de staggered animation (repetido en toda la app)

```dart
// snippet universal para animación escalonada de listas/grids
final Animation<double> animation = Tween<double>(begin: 0.0, end: 1.0).animate(
  CurvedAnimation(
    parent: animationController,
    curve: Interval((1 / itemCount) * index, 1.0, curve: Curves.fastOutSlowIn),
  ),
);
animationController.forward();
```

---

## 7. Gestión de assets

```
assets/
├── fonts/
│   ├── WorkSans-Regular.ttf
│   ├── WorkSans-Medium.ttf
│   ├── WorkSans-SemiBold.ttf
│   ├── WorkSans-Bold.ttf
│   ├── Roboto-Bold.ttf
│   ├── Roboto-Regular.ttf
│   └── Roboto-Medium.ttf
└── images/
    ├── userImage.png       # Avatar del drawer
    ├── supportIcon.png     # Icono ayuda en drawer
    ├── feedbackImage.png   # Imagen feedback screen
    └── helpImage.png       # Imagen help screen
```

Cada feature de UI tiene su propia carpeta de assets:
```
assets/
├── design_course/
├── fitness_app/
├── hotel/
└── introduction_animation/
```

Declaración en `pubspec.yaml`:

```yaml
flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/design_course/
    - assets/fitness_app/
    - assets/hotel/
    - assets/introduction_animation/
  fonts:
    - family: WorkSans
      fonts:
        - asset: assets/fonts/WorkSans-Regular.ttf
        - asset: assets/fonts/WorkSans-Medium.ttf
          weight: 500
        - asset: assets/fonts/WorkSans-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/WorkSans-Bold.ttf
          weight: 700
    - family: Roboto
      fonts:
        - asset: assets/fonts/Roboto-Bold.ttf
        - asset: assets/fonts/Roboto-Regular.ttf
        - asset: assets/fonts/Roboto-Medium.ttf
          weight: 400
```

---

## 8. Organización del código y patrones de estado

### 8.1 Estructura por feature (no por tipo)

Cada template UI es una carpeta autocontenida con:
- `*_screen.dart` — pantalla principal
- `*_app_theme.dart` — tema específico
- `model/` — data classes con datos estáticos inline
- `components/` — widgets específicos del feature

### 8.2 Patrón de estado

**Sin state management externo.** Toda la app usa:
- `StatefulWidget` + `setState` para estado local
- `AnimationController` + `TickerProviderStateMixin` para animaciones
- `FutureBuilder` con pequeños delays simulados para control de render
- Modelos con datos `static` inline (no hay API calls, todo es mock data)

### 8.3 Convenciones de código detectadas

| Convención | Ejemplo |
|-----------|---------|
| Widget methods prefix `get` + nombre | `getAppBarUI()`, `getSearchBarUI()`, `getTimeDateUI()` |
| Animation suffix en variables | `animationController`, `animation`, `_signUpMoveAnimation` |
| Model classes con `static List` de datos mock | `HotelListData.hotelList`, `Category.categoryList` |
| Enum para navegación | `DrawerIndex.HOME`, `CategoryType.ui` |
| `HexColor` helper class global | `HexColor('#54D3C2')` — definido en `main.dart` |
| `AppBar().preferredSize.height` para tamaños dinámicos | Evita hardcodear 56.0 |
| `MediaQuery.of(context).padding.top` para notch | En vez de `SafeArea` |
| `isLightMode` check local en cada build | `MediaQuery.of(context).platformBrightness` |
| `splashColor: Colors.transparent` en contenedores no-clickeables | Desactiva ripple indeseado |
| `FocusScope.of(context).requestFocus(FocusNode())` en taps | Cierra teclado al tocar fuera |

### 8.4 Modelo de datos típico

```dart
class FeatureData {
  FeatureData({
    this.imagePath = '',
    this.title = '',
    this.subtitle = '',
    this.price = 0,
    this.rating = 0.0,
  });

  String imagePath;
  String title;
  String subtitle;
  int price;
  double rating;

  static List<FeatureData> featureList = <FeatureData>[
    FeatureData(imagePath: 'assets/feature/img.png', title: 'Item 1', ...),
    // datos mock inline
  ];
}
```

---

## 9. Tema oscuro/claro

### 9.1 Detección

Cada `build()` detecta el modo así:
```dart
var brightness = MediaQuery.of(context).platformBrightness;
bool isLightMode = brightness == Brightness.light;
```

### 9.2 Aplicación

Los colores se cambian inline condicionalmente:
```dart
backgroundColor: isLightMode ? AppTheme.nearlyWhite : AppTheme.nearlyBlack,
color: isLightMode ? AppTheme.darkText : AppTheme.white,
```

### 9.3 Limitaciones

- **No hay `ThemeData.dark()` dedicado** — solo se cambian colores base (fondo y texto).
- **Los temas por feature (`HotelAppTheme`, etc.) solo definen modo light.**
- **No hay switch de tema en la UI** — depende del sistema.
- **No se usa `Theme.of(context).brightness`** ni extensiones de tema.

---

## 10. Instrucciones de uso para opencode / generación futura

Cuando generes una nueva app Flutter que herede esta estética, aplica los siguientes principios:

### Principios estéticos obligatorios

- **Fondo:** `#FEFEFE` (nearlyWhite) en modo claro, `#213333` (nearlyBlack) en oscuro.
- **Tipografía principal:** WorkSans (Regular 400, Medium 500, SemiBold 600, Bold 700). Usar Roboto como alternativa para secciones deportivas/informales.
- **Tarjetas:** `borderRadius: 16.0`, sombra `offset(4,4) blur(16) opacity(0.6)`, fondo blanco.
- **Botones:** `InkWell` con `BorderRadius.circular(24.0)` o `32.0`, splash `Colors.white24`. Preferir contenedores con `Material(color: Colors.transparent)`.
- **AppBar:** Siempre personalizada (no default), con sombra suave `offset(0,2) blur(8)`, altura dinámica vía `AppBar().preferredSize.height`.
- **Grids:** `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, childAspectRatio: 1.5)`, espaciado `12.0`.
- **Animación de entrada:** Toda lista/grid debe usar el patrón `FadeTransition` + `Transform.translate(Y: 50*(1-value))` con `Interval` staggered y `Curves.fastOutSlowIn`.
- **Drawer:** Ancho `75%` del screen, con scroll horizontal y `AnimatedIcons.arrow_menu`.
- **Padding consistente:** `16.0` horizontal estándar, `18.0` para títulos de sección, `8.0`/`12.0` para gaps.
- **Iconos:** Usar `Icons.*` de material + `FontAwesomeIcons.*` de `font_awesome_flutter` para icons específicos.
- **Ratings:** Usar `flutter_rating_bar` con estrellas coloreadas con el primary color del tema.
- **Barra de estado:** Transparente, iconos dark, navigation bar blanca.
- **Orientación:** Retrato únicamente.

### Lo que NO hace esta plantilla (y podrías agregar)

- No usa `ThemeData.dark()` — solo toggle manual de colores.
- No tiene sistema de espaciado centralizado (todo es inline).
- No usa extensiones de `BuildContext`.
- No tiene pruebas de widget significativas.
- Los datos son mock estáticos — no hay capa de datos real.
- No hay manejo de errores, loading states, ni empty states.

---

## 11. Dependencias (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  font_awesome_flutter: ^10.12.0
  flutter_rating_bar: ^4.0.1
  intl: ^0.20.2
  animations: ^2.1.1

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0
```

---

## 12. Checklist de aplicación para nueva app

- [ ] Copiar carpeta `lib/` completa como base
- [ ] Renombrar `package:best_flutter_ui_templates` → `package:mi_app` en todos los archivos
- [ ] Configurar `pubspec.yaml` con el nuevo `name` y mismas fuentes/assets
- [ ] Envolver `MaterialApp` con `theme: ThemeData(textTheme: AppTheme.textTheme, ...)`
- [ ] Sustituir botones nativos por el patrón `Material > InkWell > Container` con border radius
- [ ] Reemplazar datos mock en `model/` con datos reales o API
- [ ] Personalizar `AppTheme` (colores, fontName)
- [ ] Actualizar `home_drawer.dart` (items, avatar, nombre)
- [ ] Agregar nuevas features siguiendo el patrón `feature/*_screen.dart` + `feature/*_app_theme.dart`
- [ ] Registrar assets en `pubspec.yaml`
- [ ] Verificar staggered animation en todas las listas/grids
- [ ] Testear modo oscuro en todas las pantallas
- [ ] Ejecutar `flutter analyze` y corregir lints
