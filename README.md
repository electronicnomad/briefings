# 전자유목민 리서치 브리핑 아카이브 (briefings)

`podcast-research-o-matic` 파이프라인에서 생성된 회차별 Vox 스타일 웹 브리핑, 시각 도표, 타임스탬프 대본 및 YouTube 영상 연동을 제공하는 GitHub Pages 정적 사이트 저장소입니다.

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
│   └── YYYY-MM-DD-<slug>/      # 회차별 웹 브리핑·이미지·자막·대본
└── gundam/
    ├── index.html              # 우주세기역사가의 다락방 채널 아카이브
    └── YYYY-MM-DD-<slug>/      # 회차별 웹 브리핑·이미지·자막·대본
```

## 자동 발행 및 갱신

대용량 오디오(`MP3`)·영상(`MP4`) 원본은 포함하지 않으며, 경량 웹 정적 파일만 관리합니다. `podcast-research-o-matic`에서 새 회차를 제작하거나 아래 명령으로 일괄 동기화할 수 있습니다.

```bash
cd ../podcast-research-o-matic
./run.sh --sync-pages
./run.sh --from-script outputs/oslab/<폴더> --sync-pages --youtube-id <VIDEO_ID>
```
