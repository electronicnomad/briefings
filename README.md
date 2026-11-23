# 전자유목민 리서치 브리핑 아카이브 (briefings)

`podcast-research-o-matic` 파이프라인에서 생성된 회차별 Vox 스타일 웹 브리핑, 시각 도표, 문단 타임스탬프 연동 및 YouTube 영상 재생을 제공하는 GitHub Pages 정적 사이트 저장소입니다.

- **공개 주소:** https://electronicnomad.net/briefings/
- **운영체제 연구소 (`oslab`):** `/oslab/`
- **우주세기역사가의 다락방 (`gundam`):** `/gundam/`

## 디렉터리 구조

```text
briefings/
├── index.html                  # 전체 채널 통합 아카이브 포털
├── manifest.json               # 발행된 에피소드 메타데이터 목록
├── youtube_links.json          # 회차별 수동 매핑 YouTube 영상 ID
├── oslab/
│   ├── index.html              # 운영체제 연구소 채널 아카이브
│   └── YYYY-MM-DD-<slug>/      # 회차별 웹 브리핑·이미지·썸네일
└── gundam/
    ├── index.html              # 우주세기역사가의 다락방 채널 아카이브
    └── YYYY-MM-DD-<slug>/      # 회차별 웹 브리핑·이미지·썸네일
```

## 제작 및 YouTube 업로드 후 갱신 절차 (`require_youtube = true`)

대용량 오디오(`MP3`)·영상(`MP4`) 원본과 별도 대본(`script.md`)·자막(`subtitles.srt`) 파일은 포함하지 않으며, **YouTube 공개가 확인된 회차만** 정적 사이트에 발행해 로컬 검수 중이거나 미업로드된 회차가 먼저 노출되지 않도록 관리합니다.

1. **에피소드 제작:** `podcast-research-o-matic`에서 `./run.sh "주제명"` 또는 `./run.sh gundam "주제명"`을 실행합니다. `MP4`·`thumbnail.png`·`upload.md` 등 로컬 산출물만 생성되며 `briefings` 반영은 자동 보류됩니다.
2. **YouTube 업로드 및 공개:** 생성된 `outputs/<채널>/<폴더>/upload.md` 내용을 참고해 YouTube Studio에 영상을 올리고 **공개(Public) 상태로** 게시합니다.
3. **`briefings` 동기화 및 배포:** 아래 두 방법 중 하나로 웹 아카이브를 갱신합니다.

```bash
cd ../podcast-research-o-matic
# 방법 1 (권장): 채널의 최신 공개 영상 목록을 조회해 공개 확인된 회차만 일괄 반영 (커밋·푸시 포함)
./run.sh --sync-pages --fetch-youtube --push-pages

# 방법 2: 업로드 직후 영상 ID를 직접 지정해 해당 회차만 즉시 반영 (예약·일부 공개 선개통 시)
./run.sh --from-script outputs/oslab/<폴더> --sync-pages --youtube-id <VIDEO_ID_또는_URL> --push-pages
```
