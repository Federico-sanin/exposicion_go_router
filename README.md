# GoRouter Demo — Flutter

Demo universitaria para explicar navegación con **go_router** en Flutter.

## ¿Qué demuestra?

| Concepto | Dónde verlo |
|---|---|
| Instalar `go_router` | `pubspec.yaml` |
| Definir rutas con `GoRoute` | `main.dart` — `_router` |
| Usar `MaterialApp.router` | `main.dart` — `MyApp` |
| Navegar con `context.go()` | Botones en cada pantalla |

## Rutas

| Ruta | Pantalla |
|---|---|
| `/` | Home |
| `/profile` | Perfil |
| `/settings` | Configuración |

## Estructura del proyecto

```
lib/
└── main.dart   ← todo el código está aquí (router + 3 pantallas)
pubspec.yaml    ← dependencia go_router añadida
```

## Cómo ejecutar

```bash
# 1. Instalar dependencias
flutter pub get

# 2. Correr en el dispositivo/emulador conectado
flutter run
```

> Requiere Flutter 3.x o superior y un emulador Android/iOS activo o dispositivo físico conectado.

## Dependencias

```yaml
go_router: ^14.0.0
```

## Conceptos clave (para la exposición)

**1. GoRouter** — objeto que centraliza todas las rutas de la app.

**2. GoRoute** — cada ruta tiene un `path` y un `builder` que retorna la pantalla.

**3. MaterialApp.router** — reemplaza `MaterialApp` para que Flutter use GoRouter internamente.

**4. context.go('/ruta')** — navega reemplazando la pantalla actual (sin apilar historial). Equivale a `Navigator.pushReplacement`.
