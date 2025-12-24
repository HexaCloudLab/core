```mermaid
flowchart TD
  A["Dev escreve App (DSL ou TS/JSX)"] --> B["Compiler: Parser -> AST -> IR"]
  B --> C["Bundle do App: UI Tree + Styles + Assets + Manifest"]

  C --> D["Host Desktop (Windows, Linux, macOS)"]

  subgraph R["Runtime (substituto do Electron)"]
    E["App Runtime (WASM ou JS sandbox)"]
    F["UI Runtime: Reconciliação e diffs"]
    G["Style Engine (CSS subset): cascade, vars, selectors"]
    H["Layout Engine: flexbox, box model, scroll"]
    I["Text Engine: shaping, font fallback, selection"]
    J["Renderer GPU: display list, composition, caching"]
    K["Input + A11y: focus, keyboard, IME, semantics"]
    L["Native Bridge: filesystem, notificações, tray, mídia"]
  end

  D --> R

  E --> F
  F --> G
  G --> H
  H --> I
  I --> J

  K --> F
  K --> I

  E --> L
  L --> D

  subgraph P["Packaging e Update"]
    M["Packager: MSI/EXE, DMG/APP, Flatpak/AppImage"]
    N["Updater: assinaturas, delta updates, rollback"]
  end

  C --> M
  M --> D
  N --> D
```
