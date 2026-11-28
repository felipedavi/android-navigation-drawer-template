# Android Navigation Drawer Activity Template (Kotlin + XML)

Template completo no padrão clássico de **Navigation Drawer Activity** do Android Studio, usando **Views (XML)**, **Kotlin**, **ViewBinding**, **Navigation Component** e **ViewModel / LiveData**.

Ideal para iniciar projetos Android com menu lateral clássico (Material Components) sem precisar recriar manualmente toda a estrutura que foi removida ou simplificada nos templates mais recentes do Android Studio.

---

## O que vem incluído

- **Menu lateral (`DrawerLayout` + `NavigationView`)** com cabeçalho clássico em gradiente (`nav_header_main.xml` + `side_nav_bar.xml`).
- **Barra superior (`AppBarLayout` + `Toolbar`)** integrada ao `NavigationUI` (ícone hambúrguer e título automático por tela) + menu overflow (`Settings`).
- **Botão flutuante (`FloatingActionButton`)** com `Snackbar` de exemplo.
- **3 telas prontas com `Fragment` + `ViewModel` + `ViewBinding`:**
  - `HomeFragment` / `HomeViewModel`
  - `GalleryFragment` / `GalleryViewModel`
  - `SlideshowFragment` / `SlideshowViewModel`
- **Grafo de navegação (`mobile_navigation.xml`)** configurado com `FragmentContainerView` (`NavHostFragment`).
- **Temas claro e escuro** (`values/themes.xml` e `values-night/themes.xml`) no estilo clássico Material Components (roxo/teal).
- **Suporte a Android 15+ (Edge-to-Edge):** ajuste automático de `WindowInsets` na `AppBarLayout` e no `FAB`.
- **Fechamento inteligente do Drawer** ao pressionar o botão Voltar (`OnBackPressedDispatcher`).

---

## Estrutura do projeto

```text
app/src/main/
├── java/com/example/navigationdrawer/
│   ├── MainActivity.kt
│   └── ui/
│       ├── home/       (HomeFragment.kt, HomeViewModel.kt)
│       ├── gallery/    (GalleryFragment.kt, GalleryViewModel.kt)
│       └── slideshow/  (SlideshowFragment.kt, SlideshowViewModel.kt)
└── res/
    ├── drawable/       (side_nav_bar.xml, ic_menu_*, ic_launcher_*)
    ├── layout/         (activity_main, app_bar_main, content_main, nav_header_main, fragment_*)
    ├── menu/           (activity_main_drawer.xml, main.xml)
    ├── mipmap-anydpi*/ (ic_launcher.xml, ic_launcher_round.xml)
    ├── navigation/     (mobile_navigation.xml)
    └── values*/        (colors.xml, dimens.xml, strings.xml, themes.xml)
```

---

## Como usar este template

1. Clique em **Use this template → Create a new repository** no GitHub.
2. Clone o novo repositório e abra no **Android Studio**.
3. (Opcional) Renomeie o pacote `com.example.navigationdrawer`:
   - Atualize `namespace` e `applicationId` em `app/build.gradle.kts`.
   - Renomeie o pacote em `app/src/main/java/...` usando **Refactor → Rename** no Android Studio.
   - Atualize o `app_name` em `app/src/main/res/values/strings.xml`.
4. Sincronize o Gradle e execute o app.

---

## Como adicionar novas telas no Drawer

1. Crie um novo `Fragment` e o layout XML correspondente (ex.: `ProfileFragment` e `fragment_profile.xml`).
2. Adicione o item em `app/src/main/res/menu/activity_main_drawer.xml`:
   ```xml
   <item
       android:id="@+id/nav_profile"
       android:icon="@drawable/ic_menu_camera"
       android:title="Profile" />
   ```
3. Registre o destino com o **mesmo `id`** em `app/src/main/res/navigation/mobile_navigation.xml`:
   ```xml
   <fragment
       android:id="@+id/nav_profile"
       android:name="com.example.navigationdrawer.ui.profile.ProfileFragment"
       android:label="Profile"
       tools:layout="@layout/fragment_profile" />
   ```
4. Inclua `R.id.nav_profile` no `setOf(...)` do `AppBarConfiguration` em `MainActivity.kt` para manter o ícone de menu (hambúrguer) na barra superior.

---

## Requisitos

- **Android Studio** recente (compatível com AGP 9.5+ / Gradle 9.9.2)
- **Android SDK:** `minSdk 24`, `targetSdk 36`, `compileSdk 37`
- **JDK:** 17+ (testado com JDK 25)
