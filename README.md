# 자기소개 앱 (SelfIntro)

**Kotlin**과 **Jetpack Compose**, 그리고 **Room Database**를 활용하여 제작한 Android 자기소개 애플리케이션입니다.  
프로필 정보(이름, 학과, 관심 분야, 나의 꿈)를 깔끔한 Material Design 3 UI로 보여주며, 인터랙티브 버튼과 로컬 데이터베이스 기반의 CRUD(저장·조회·수정·삭제) 기능을 제공합니다.

---

## 1. 프로젝트 소개

- **앱 이름**: 자기소개 (`SelfIntro`)
- **개발자(기본 프로필)**: 최환희 (컴퓨터공학과)
- **목적**: Jetpack Compose의 선언형 UI와 상태 관리(`State`), Room Database를 활용한 영구 데이터 저장 구조를 학습하고 구현하기 위한 Android 프로젝트입니다.
- **아키텍처**: MVVM (`ViewModel` + `StateFlow`) 및 Repository 패턴

---

## 2. 개발 환경

| 구분 | 내용 |
| :--- | :--- |
| **Language** | Kotlin `2.4.21` |
| **UI Framework** | Jetpack Compose (BOM `2024.09.00`, Material Design 3) |
| **Local Database** | Room `2.7.0` (`room-runtime`, `room-ktx`, `room-compiler` via KSP `2.3.5`) |
| **Async / Reactive** | Kotlin Coroutines `1.10.2`, Flow / StateFlow |
| **Lifecycle / ViewModel** | AndroidX Lifecycle `2.8.7` (`lifecycle-viewmodel-compose`, `lifecycle-runtime-compose`) |
| **Build System** | Gradle `9.3.1`, Android Gradle Plugin `9.1.1` (Kotlin DSL) |
| **SDK Version** | `minSdk 24` / `targetSdk 36` / `compileSdk 36` |
| **JDK** | Java `11` |
| **Testing** | JUnit4, Kotlinx Coroutines Test, Robolectric `4.16.1`, Compose UI Test |

---

## 3. 주요 기능

1. **프로필 카드 및 기본 정보 표시**
   - 상단 프로필 아바타 이미지, 이름(`최환희`), 학과(`컴퓨터공학과`), 관심 분야(`인공지능`, `앱 개발` 칩 태그) 표시
2. **인터랙티브 버튼 & 애니메이션 배너**
   - **인사하기**: 클릭 시 `"반갑습니다!"` 환영 메시지 카드가 부드러운 스프링 애니메이션과 함께 표시/토글됩니다.
   - **나의 꿈**: 클릭 시 DB에 저장된 꿈 메시지(기본값: `"저는 훌륭한 AI 개발자가 되고 싶습니다!"`)가 표시됩니다.
   - **나의 취미**: 클릭 시 `"게임 구조 구상"` 메시지 카드가 표시됩니다.
3. **Room Database 기반 자기소개 CRUD 및 영구 저장**
   - **저장 (Create)**: `+ 새로 저장` 버튼을 통해 새로운 이름, 학과, 관심 분야, 나의 꿈을 SQLite DB에 추가합니다.
   - **조회 (Read)**: 하단 `저장된 자기소개 목록`에서 저장된 프로필들을 실시간(`Flow`)으로 확인하고 선택해 화면에 반영합니다.
   - **수정 (Update)**: 현재 프로필 카드 또는 목록의 수정 아이콘을 눌러 기존 정보를 수정합니다.
   - **삭제 (Delete)**: 개별 프로필을 삭제할 수 있으며, 모든 항목 삭제 시 빈 상태 안내 화면과 `기본 프로필 불러오기` 버튼을 제공합니다.
   - 앱을 완전히 종료하고 재실행해도 추가·수정·삭제된 상태가 그대로 유지됩니다.

---

## 4. 데이터베이스 구조

로컬 SQLite 데이터베이스 관리를 위해 **Entity → DAO → Database → Repository → ViewModel** 계층으로 분리했습니다.

### 테이블 스키마 (`profiles`)

`ProfileEntity.kt`에 정의된 테이블 구조입니다.

| 컬럼명 | 타입 | 제약 조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | `Int` | `PrimaryKey(autoGenerate = true)` | 프로필 고유 식별자 (자동 증가) |
| `name` | `String` | `NOT NULL` | 이름 |
| `department` | `String` | `NOT NULL` | 학과 |
| `interests` | `String` | `NOT NULL` | 관심 분야 (쉼표 `,`로 구분하여 칩으로 렌더링) |
| `dream` | `String` | `NOT NULL` | 나의 꿈 메시지 |
| `updatedAt` | `Long` | `NOT NULL` | 생성 및 마지막 수정 시각 (Epoch millis) |

### 계층별 역할

- **Entity (`data/ProfileEntity.kt`)**: `@Entity(tableName = "profiles")`로 테이블과 컬럼을 정의합니다.
- **DAO (`data/ProfileDao.kt`)**:
  - `getAllProfiles(): Flow<List<ProfileEntity>>` — 실시간 목록 조회
  - `getProfileById(id: Int): ProfileEntity?` — 단건 조회
  - `insertProfile(profile: ProfileEntity): Long` — 신규 저장 (`suspend`)
  - `updateProfile(profile: ProfileEntity)` — 정보 수정 (`suspend`)
  - `deleteProfile(profile: ProfileEntity)` — 정보 삭제 (`suspend`)
- **Database (`data/AppDatabase.kt`)**: 싱글톤 `RoomDatabase` 인스턴스를 생성하며, 앱 최초 설치 후 DB 파일이 생성될 때 `InitialDataCallback.onCreate()`를 통해 기본 프로필(`최환희`)을 1회 자동 삽입합니다.
- **Repository (`data/ProfileRepository.kt`)**: DAO 호출을 추상화하여 ViewModel에 제공합니다.
- **ViewModel (`ui/ProfileViewModel.kt`)**: `Flow`를 `StateFlow<ProfileUiState>`로 변환해 Compose UI가 생명주기에 맞춰 안전하게 구독(`collectAsStateWithLifecycle`)하도록 관리합니다.

---

## 5. 실행 방법

### 1) 저장소 클론
```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd SelfIntro
```

### 2) Android Studio에서 실행 (권장)
1. **Android Studio**에서 프로젝트 루트 폴더를 엽니다 (`Open`).
2. Gradle Sync가 완료될 때까지 기다립니다.
3. Android 에뮬레이터(API 24 이상) 또는 실제 기기를 연결한 뒤 **Run (`Shift + F10`)** 버튼을 클릭합니다.

### 3) 터미널(Gradle CLI)로 빌드 및 테스트
```bash
# 디버그 APK 빌드
./gradlew assembleDebug

# JVM 단위 테스트 실행 (ViewModel CRUD 검증)
./gradlew :app:testDebugUnitTest --tests "com.example.ExampleUnitTest"
```

---

## 6. 개발 과정

1. **1단계 — 기본 자기소개 UI 구현 (Jetpack Compose)**
   - 이름(`최환희`), 학과(`컴퓨터공학과`), 관심 분야(`인공지능`, `앱 개발`)를 보여주는 Material 3 카드 UI, 커스텀 테마 및 앱 아이콘/아바타 리소스 구성
   - `remember`와 `mutableStateOf`를 활용한 `'인사하기'` 버튼 및 `'반갑습니다!'` 애니메이션 배너 구현
2. **2단계 — 인터랙티브 기능 확장**
   - `'나의 꿈'` 버튼 추가 및 `'저는 훌륭한 AI 개발자가 되고 싶습니다!'` 메시지 배너 구현
   - `'나의 취미'` 버튼 추가 및 `'게임 구조 구상'` 메시지 배너 구현
3. **3단계 — Room Database 연동 및 CRUD 구현**
   - KSP 기반 Room 의존성 활성화 및 `ProfileEntity`, `ProfileDao`, `AppDatabase`, `ProfileRepository`, `ProfileViewModel` 구현
   - 추가/수정 다이얼로그(`ProfileEditDialog`), 저장된 목록 조회/선택/삭제(`SavedProfilesSection`), 빈 상태 복구 카드(`EmptyProfileCard`) 추가
   - `ProfileViewModel` CRUD 동작을 검증하는 단위 테스트(`ExampleUnitTest`) 작성

### 프로젝트 폴더 구조
```text
app/src/main/java/com/example/
├── MainActivity.kt              # 앱 진입점 및 메인 화면(SelfIntroScreen)
├── data/
│   ├── AppDatabase.kt           # Room 데이터베이스 싱글톤 및 초기 데이터 시드
│   ├── ProfileDao.kt            # CRUD 쿼리 인터페이스 (Flow & suspend)
│   ├── ProfileEntity.kt         # profiles 테이블 엔티티
│   └── ProfileRepository.kt     # 데이터 저장소 추상화 계층
└── ui/
    ├── ProfileComponents.kt     # 헤더, 정보 카드, 배너, 저장 목록 UI 컴포넌트
    ├── ProfileEditDialog.kt     # 자기소개 추가/수정 다이얼로그
    ├── ProfileViewModel.kt      # UI 상태(StateFlow) 및 CRUD 비즈니스 로직
    └── theme/                   # Material 3 색상(Color), 타이포그래피(Type), 테마(Theme)
```

---

## 7. 실행 화면

> GitHub에 업로드할 때 에뮬레이터 또는 기기에서 캡처한 스크린샷 이미지를 `docs/screenshots/` 폴더에 넣고 아래 이미지 경로를 연결해 주세요.

| 메인 자기소개 화면 | 버튼 클릭 (인사/꿈/취미) |
| :---: | :---: |
| ![메인 화면](docs/screenshots/main_screen.png) | ![메시지 배너](docs/screenshots/banners_screen.png) |
| 기본 프로필 및 정보 카드 표시 | 버튼 클릭 시 애니메이션 배너 표시 |

| 자기소개 추가 / 수정 다이얼로그 | 저장된 자기소개 목록 (Room DB) |
| :---: | :---: |
| ![추가 및 수정](docs/screenshots/edit_dialog.png) | ![저장 목록](docs/screenshots/saved_list.png) |
| 이름·학과·관심 분야·나의 꿈 입력 폼 | 저장된 프로필 조회·선택·수정·삭제 |
