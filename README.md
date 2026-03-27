# Blueprint

건축물 설계도 저장/미리보기/배치 플러그인 for Paper 1.21+

A schematic save/preview/paste plugin for Paper 1.21+

![Preview Demo](preview-demo.gif)

![Paste Demo](paste-demo.gif)

![Screenshot](screenshot.png)

---

## 한국어

### 소개

**Blueprint**는 마인크래프트 Paper 서버에서 건축물을 복사하고, 저장하고, 미리보기로 확인한 후 배치할 수 있는 플러그인입니다.

Paper 1.19.4+에서 추가된 **BlockDisplay 엔티티** 기반 미리보기를 사용하여, 배치 전에 건축물의 위치와 방향을 실시간으로 확인할 수 있습니다. 미리보기는 해당 플레이어에게만 보이며 서버 성능에 영향을 주지 않습니다.

### 주요 기능

- **영역 선택 & 복사** — 완드(나무 도끼)로 두 코너를 선택하고 영역을 복사
- **설계도 저장/불러오기** — `.bpschem` 파일로 저장하여 영구 보관, 개인/서버 구분 관리
- **실시간 미리보기** — BlockDisplay 기반으로 배치 전 위치 확인, 마우스 휠로 거리 조절
- **회전 & 반전** — 90°/180°/270° 회전, X/Z축 반전 지원
- **되돌리기 (Undo)** — 마지막 배치를 원래대로 되돌리기
- **대규모 건축 지원** — 틱 분산 복사/붙여넣기로 서버 렉 없이 대규모 건축물 처리
- **유연한 설정** — 축별 크기 제한, 최대 블록 수, 미리보기 거리 등 config.yml로 조절

### 명령어

| 명령어 | 설명 | 권한 |
|--------|------|------|
| `/bp wand` | 선택 완드 지급 | `blueprint.wand` |
| `/bp copy` | 선택 영역 복사 | `blueprint.copy` |
| `/bp save <이름>` | 클립보드를 파일로 저장 | `blueprint.save` |
| `/bp load <이름>` | 파일을 클립보드로 불러오기 | `blueprint.load` |
| `/bp preview [이름]` | 미리보기 시작/종료 | `blueprint.preview` |
| `/bp paste` | 현재 시선 위치에 배치 | `blueprint.paste` |
| `/bp rotate [90/180/270]` | 회전 | `blueprint.preview` |
| `/bp flip <x\|z>` | 축 반전 | `blueprint.preview` |
| `/bp undo` | 마지막 배치 되돌리기 | `blueprint.undo` |
| `/bp list [페이지]` | 저장 목록 보기 | `blueprint.list` |
| `/bp info [이름]` | 스케마틱 정보 | `blueprint.info` |
| `/bp delete <이름>` | 스케마틱 삭제 | `blueprint.delete.own` |
| `/bp reload` | 설정 리로드 | `blueprint.reload` |

### 미리보기 모드 조작법

| 조작 | 동작 |
|------|------|
| **F키 (아이템 스왑)** | 현재 위치에 배치 |
| **Q키 (아이템 드롭)** | 미리보기 취소 |
| **스니크 + 우클릭** | 90° 회전 |
| **스니크 + 좌클릭** | X축 반전 |
| **마우스 휠** | 미리보기 거리 조절 |

### 권한

| 권한 | 설명 | 기본값 |
|------|------|--------|
| `blueprint.use` | 기본 기능 모두 사용 | 모든 플레이어 |
| `blueprint.admin` | 관리자 기능 (reload, 서버 저장, 타인 삭제) | OP |
| `blueprint.delete.any` | 다른 플레이어의 스케마틱 삭제 | OP |
| `blueprint.reload` | 설정 리로드 | OP |
| `blueprint.server.save` | 서버 공용 스케마틱 저장 | OP |

### 설정 (config.yml)

```yaml
# 복사 크기 제한 (축별)
max-copy-size-x: 64
max-copy-size-y: 64
max-copy-size-z: 64

# 최대 총 블록 수
max-copy-volume: 100000

# 틱 분산 복사 기준 블록 수
async-copy-threshold: 10000

# 붙여넣기 최대 블록 수
max-paste-blocks: 100000

# 공기 블록 스킵
skip-air-on-paste: true

# 미리보기 최대 블록 수
max-preview-blocks: 5000

# 미리보기 업데이트 간격 (틱)
preview-update-ticks: 5

# 미리보기 기본/최소/최대 거리
preview-reach: 12
preview-min-reach: 2
preview-max-reach: 64

# 플레이어당 최대 저장 개수 (0 = 무제한)
max-player-schematics: 50

# 완드 아이템
wand-material: WOODEN_AXE

# Undo 스택 크기
undo-stack-size: 5
```

### 설치 방법

1. [Releases](../../releases) 페이지에서 최신 `Blueprint-x.x.x.jar`를 다운로드합니다.
2. 서버의 `plugins/` 폴더에 JAR 파일을 넣습니다.
3. 서버를 재시작합니다.
4. `plugins/Blueprint/config.yml`에서 설정을 조절합니다.

### 요구 사항

- **Paper 1.21 이상** (또는 Paper fork — Purpur, Pufferfish 등)
- **Java 21 이상**

---

## English

### Introduction

**Blueprint** is a Minecraft Paper plugin that lets you copy, save, preview, and paste structures with ease.

It uses **BlockDisplay entities** (added in Paper 1.19.4+) for real-time preview, allowing you to see exactly where your build will be placed before committing. The preview is only visible to you and has no impact on server performance.

### Features

- **Area Selection & Copy** — Select two corners with a wand (wooden axe) and copy the region
- **Schematic Save/Load** — Save as `.bpschem` files for permanent storage, with personal and server-wide categories
- **Real-time Preview** — BlockDisplay-based preview before placement, with mouse wheel distance control
- **Rotation & Flip** — 90/180/270 degree rotation, X/Z axis flip
- **Undo** — Revert the last paste operation
- **Large Build Support** — Tick-distributed copy/paste to prevent server lag with massive structures
- **Flexible Configuration** — Per-axis size limits, max block counts, preview distance, and more via config.yml

### Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/bp wand` | Get selection wand | `blueprint.wand` |
| `/bp copy` | Copy selected area | `blueprint.copy` |
| `/bp save <name>` | Save clipboard to file | `blueprint.save` |
| `/bp load <name>` | Load file to clipboard | `blueprint.load` |
| `/bp preview [name]` | Toggle preview mode | `blueprint.preview` |
| `/bp paste` | Paste at current look position | `blueprint.paste` |
| `/bp rotate [90/180/270]` | Rotate | `blueprint.preview` |
| `/bp flip <x\|z>` | Flip axis | `blueprint.preview` |
| `/bp undo` | Undo last paste | `blueprint.undo` |
| `/bp list [page]` | List saved schematics | `blueprint.list` |
| `/bp info [name]` | Schematic info | `blueprint.info` |
| `/bp delete <name>` | Delete schematic | `blueprint.delete.own` |
| `/bp reload` | Reload config | `blueprint.reload` |

### Preview Mode Controls

| Control | Action |
|---------|--------|
| **F key (swap items)** | Place at current position |
| **Q key (drop item)** | Cancel preview |
| **Sneak + Right-click** | Rotate 90 degrees |
| **Sneak + Left-click** | Flip X axis |
| **Mouse Wheel** | Adjust preview distance |

### Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `blueprint.use` | All basic features | Everyone |
| `blueprint.admin` | Admin features (reload, server save, delete others) | OP |
| `blueprint.delete.any` | Delete other players' schematics | OP |
| `blueprint.reload` | Reload configuration | OP |
| `blueprint.server.save` | Save server-wide schematics | OP |

### Configuration (config.yml)

See the Korean section above for the full config reference — all keys and comments are self-explanatory.

### Installation

1. Download the latest `Blueprint-x.x.x.jar` from the [Releases](../../releases) page.
2. Place the JAR file in your server's `plugins/` folder.
3. Restart the server.
4. Adjust settings in `plugins/Blueprint/config.yml`.

### Requirements

- **Paper 1.21 or higher** (or Paper forks — Purpur, Pufferfish, etc.)
- **Java 21 or higher**

---

## Issues / 문제 보고

버그를 발견하거나 기능 제안이 있으시면 [Issues](../../issues) 탭에서 알려주세요!

If you find any bugs or have feature suggestions, please report them in the [Issues](../../issues) tab!

---

## License

This project is provided as-is. You are free to use it on your server.
