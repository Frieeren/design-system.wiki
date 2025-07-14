폴더 정리 및 도메인 규칙 정의

- 기능단위 개발
- 각 layer마다 책임 분리
  - common: 서비스 로직과 무관한 공통 로직
  - shared:공통 서비스 로직
  - features: 경로 단위의 서비스 로직 + interface
- 검증 책임 분리(데이터 구조 유효성검증 = zod, 도메인 규칙 = entity 내부)

```
figma-componentgen-plugin
└─ src
   ├─ Main.tsx
   ├─ code.ts
   ├─ common
   │  ├─ styles
   │  │  ├─ global.css
   │  │  └─ ui.css
   ├─ shared
   │  ├─ entities
   │  │  ├─ Layer.ts // figma node to json에서 key layer
   │  │  └─ Component.ts // json to component에서 mapping table에서 사용할 key component
   │  ├─ exception
   │  │  ├─ BaseException.ts
   │  │  ├─ LayerException.ts
   │  │  └─ ComponentException.ts
   │  ├─ types
   │  │  ├─ figma.types.ts
   │  │  └─ component.types.ts
   │  └─ utils
   │     ├─ copyToClipboard.ts
   │     └─ figmaStorage.ts
   └─ features
      └─ (tabs)
         ├─ publish
         │  ├─ PublishTabPage.tsx
         │  ├─ PublishTabContainer.tsx
         │  └─ service
         │     └─ figmaToJson.service.ts
         └─ setting
            ├─ SettingTabPage.tsx
            ├─ SettingTabContainer.tsx
            └─ service
               └─ jsonToComponent.service.ts
```