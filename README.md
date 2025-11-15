# Brick Breaker – Flutter + Flame

Joguinho estilo **quebra tijolos (Brick Breaker)** feito em **Flutter** usando o engine **Flame**.  
Projeto pensado para rodar em **Windows** e **Android** (via Android Studio).

---

## 🎮 Funcionalidades

- Bola com física simples e colisão.
- Tijolos em colunas coloridas, com dificuldade crescente.
- Raquete controlada por:
  - **Setas Esquerda/Direita** (teclado).
  - Toques/deslizes (no celular).
- Telas de:
  - **Bem-vindo** (Tap to Play)
  - **Game Over**
  - **You Won**
- Placar dinâmico no topo.

---

## 🛠 Tecnologias

- [Flutter](https://flutter.dev/)
- [Flame](https://pub.dev/packages/flame)
- [google_fonts](https://pub.dev/packages/google_fonts)
- [flutter_animate](https://pub.dev/packages/flutter_animate)

---

## 📦 pubspec.yaml

Dependências principais usadas no projeto:

```yaml
dependencies:
  flutter:
    sdk: flutter

  flame: ^1.18.0
  google_fonts: ^6.2.1
  flutter_animate: ^4.5.0
