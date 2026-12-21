<img width="100%" alt="Plobby banner" src="https://github.com/user-attachments/assets/c6398688-ebe7-4fdf-9055-6fd2d1da80fa" />

<br>

해변을 걸으며 쓰레기를 줍는 **플로깅**, 바닷속 쓰레기를 줍는 **플로빙**.<br>
Plobby와 함께라면 나의 작은 줍기가 모두의 깨끗한 바다로 이어져요.

<img src="https://github.com/user-attachments/assets/6a31c332-6a20-49b6-8ad4-6fddb6e24444" width="20" align="absmiddle"> [App Store에서 보기 →](https://apps.apple.com/kr/app/plobby-%ED%95%B4%EB%B3%80-%EC%A0%95%ED%99%94-%EA%B8%B0%EB%A1%9D/id6831732389)

<br>

<!-- # Screenshot
### 기록하기
| 활동 선택 | 기록 작성 | 쓰레기 모으기 | 리워드 |
| :---: | :---: | :---: | :---: |
| <img src="" width="200"> | <img src="" width="200"> | <img src="" width="200"> | <img src="" width="200"> |

### 함께하기
| 공동 목표 | 쓰레기 컬렉션 | 해변 지도 |
| :---: | :---: | :---: |
| <img src="" width="200"> | <img src="" width="200"> | <img src="" width="200"> |

### 시작하기
| 온보딩 | 기록 상세 | 마이 |
| :---: | :---: | :---: |
| <img src="" width="200"> | <img src="" width="200"> | <img src="" width="200"> |

<br> -->

# Tech Stack
| Category | Tools & Technologies |
| :--- | :--- |
| **IDE** | Xcode 26.4 |
| **Minimum Deployment Target** | iOS 26.0 |
| **Language** | Swift 6 |
| **UI Framework** | SwiftUI |
| **Architecture** | TCA (The Composable Architecture) |
| **Backend** | Supabase |
| **Authentication** | Sign in with Apple, Supabase Auth |
| **Push Notification** | FCM (Firebase Cloud Messaging) |
| **Map / Location** | MapKit, Core Location |
| **Animation** | SpriteKit, Core Motion |
| **Concurrency** | Swift Concurrency |
| **Test** | Swift Testing |
| **Package Manager** | SPM (Swift Package Manager) |

<br>

# Architecture
<img width="100%" alt="Plobby 데이터 흐름" src="https://github.com/user-attachments/assets/647b0662-cad0-4230-ae4c-ea1dca72723e" />

<br>

# Foldering
<img width="100%" alt="Plobby 레이어 구조" src="https://github.com/user-attachments/assets/57b8a5d5-0098-4376-a77e-6471ffc5f959" />

```
📁 Plobby
├── 📁 Plobby
│   ├── 📁 App              # 진입점 · 루트 흐름(온보딩 · 로그인 · 메인 탭 전환) · 푸시 등록
│   ├── 📁 Features         # 화면 단위 기능, Feature(Reducer)와 View를 1:1로 관리
│   │   ├── 📁 Common       # 화면이 있는 공용 기능
│   │   ├── 📁 Record
│   │   │   ├── 📁 RecordForm
│   │   │   ├── 📁 RecordReward
│   │   │   ├── 📝 RecordFlowFeature
│   │   │   └── 📝 RecordView
│   │   └── ...             # Home, Map, Collection, My 등 화면별 폴더
│   ├── 📁 Domain           # Entity · 입력 규칙
│   ├── 📁 Clients          # 외부 통신 Dependency Client
│   │   ├── 📁 Supabase
│   │   ├── 📁 Record
│   │   │   ├── 📁 DTO (Request / Response)
│   │   │   ├── 📝 RecordClient
│   │   │   └── 📝 DependencyValues+Record
│   │   └── ...             # 기능별 Client
│   ├── 📁 Core             # 디자인 시스템 · Extension · 공용 Enum · 로거
│   │   ├── ⚙️ Config.xcconfig
│   │   └── ⚙️ GoogleService-Info.plist
│   └── 📁 Resources        # 에셋 · 폰트 · beaches.json
├── 📁 PlobbyTests
└── 📁 PlobbyUITests
```

- `import Supabase`는 `Clients/` 안에서만 사용합니다.
- DTO는 `Clients/` 밖으로 내보내지 않고, Feature에서는 `Domain/`의 Entity만 사용합니다.
- `Domain/`은 SwiftUI, TCA, Supabase를 import하지 않습니다.
- `Core/`는 특정 Feature를 참조하지 않습니다.
- `Features/Common`은 화면이 있는 공용 기능, `Core/`는 화면 로직이 없는 공용 코드입니다.

> `Core/Config.xcconfig`, `Core/GoogleService-Info.plist`는 저장소에 포함되지 않습니다. 팀 채널에서 받아 같은 위치에 넣어 주세요.

<br>

# Convention
## Code Style
[Swift 스타일쉐어 가이드](https://github.com/StyleShare/swift-style-guide)를 기반으로 하되, 팀원의 기존 스타일과 SwiftUI 프로젝트 특성을 반영하여 일부 규칙은 재정의했습니다.
[코딩 컨벤션](https://furtive-purchase-33f.notion.site/3e4fe29d786d80edbdc0fc5d656d785c) 문서를 참고해주세요!

## Commit
| 타입 | 설명 |
| :---: | --- |
| `add` | 파일, 에셋 추가 |
| `chore` | 자잘한 코드 수정 |
| `docs` | 문서 작성 및 수정 (README.md 등) |
| `feat` | 기능 구현 |
| `fix` | 버그 수정 |
| `refactor` | 코드 리팩토링 |
| `style` | UI 작업 |
| `delete` | 코드 또는 파일 삭제 |
| `setting` | 프로젝트 세팅 |

```
[타입/#이슈번호] 설명
ex) [style/#12] 로그인 버튼 UI 컴포넌트 구현
```

- 타입은 반드시 소문자로 작성합니다.
- 설명은 한글로, 50자 이내의 명사형으로 간결하게 작성합니다. (Ex. ~ 구현, ~ 추가)
- 너무 많은 내용을 한 번에 커밋하지 않고, 잘 쪼개서 커밋해주세요.

## Branch
| 브랜치 | 설명 |
| :---: | --- |
| `main` | 배포 브랜치 |
| `develop` | 개발 통합 브랜치 (디폴트) |
| `타입/#이슈번호-작업명` | 작업 브랜치 |

```
타입/#이슈번호-작업명
ex) feat/#3-login
```

- 타입은 [Commit](#commit) 컨벤션과 동일합니다.
- 작업명은 영어 소문자로 작성하고, 단어는 `-`로 연결합니다. (Ex. `style/#12-login-button`)
- 디폴트 브랜치는 `develop`으로 설정합니다.
- `main`에는 직접 커밋하지 않으며, 배포 시점에 `develop` → `main` PR로만 반영합니다.

<br>

# Git Flow
1. 작업할 내용에 대한 이슈를 생성합니다.
2. 이슈 번호를 확인하고, 브랜치 컨벤션에 맞게 **GitHub에서** 브랜치를 생성합니다.
   - 반드시 최신 `develop` 브랜치에서 파생해야 합니다.
   - 로컬에서는 `git fetch origin` → `git switch 브랜치이름`으로 이동합니다.
3. 작업 내용을 적당히 쪼개어 로컬에서 `commit` 합니다.
4. 작업이 완료되면 `push` 후 PR을 자세히 작성합니다.
   - `push` 전 최신 `develop`을 작업 브랜치에 `merge` 하고, 빌드되는지 꼭 확인합니다.
5. 코드 리뷰 후 모든 개발 팀원의 `approve`를 받으면 `develop`에 `merge` 합니다.
   - `merge` 후 원격 브랜치는 삭제합니다. (로컬 브랜치는 남겨두는 것을 권장합니다.)
6. `merge` 후 팀원에게 알리고, 모든 팀원은 로컬 `develop`을 최신화합니다.

<br>

# Team Members
| <img width="150" alt="에린" src="https://github.com/user-attachments/assets/d830d81a-47fb-4f14-9ad0-c8c06dec642c" /> | <img width="150" alt="신디" src="https://github.com/user-attachments/assets/7f829dbc-86e2-4b11-9ba5-d07e0fded1b9" /> | <img width="150" alt="로시" src="https://github.com/user-attachments/assets/6b773a35-c9c9-4e6c-9904-c1f9bf17bb38" /> | <img width="150" alt="지나" src="https://github.com/user-attachments/assets/715580c7-6622-4137-a411-1d4512297a8e" /> | <img width="150" alt="더스틴" src="https://github.com/user-attachments/assets/6e89e169-9293-4667-ae3e-becd3c0c7547" /> |
| :--: | :--: | :--: | :--: | :--: |
| [김예빈](https://github.com/ErinKYB) | [이선우](https://github.com/dlsundn) | [이은지](https://github.com/oeunji) | [정지나](https://github.com/J1naChung) | [허승준](https://github.com/dev-domo) |
| 에린(Erin) | 신디(Cindy) | 로시(Rossi) | 지나(Jina) | 더스틴(Dustin) |
| Product Designer | iOS • Server Developer | iOS Developer | Product Designer • PM | iOS • Server Developer |
