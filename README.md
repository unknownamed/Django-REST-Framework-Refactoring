# Django REST API 리팩터링

APIView로 직접 작성했던 블로그 API를 `ModelViewSet`과 `SimpleRouter`로 다시 만든 프로젝트입니다. 메서드마다 반복하던 조회·생성·수정·삭제 코드를 줄이고, `@action`으로 글 하나에 적용하는 제목 변경 기능을 추가했습니다.

<img src="docs/images/drf-viewset-api-demo.gif" width="720" alt="인증 확인, 게시글 생성, 전체 수정, 제목 변경 액션과 삭제 요청 시연">

[시연 영상 재생](https://cdn.jsdelivr.net/gh/unknownamed/Django-REST-Framework-Refactoring@7194d1cf341703d1be3a45a150cbdc223226145a/docs/demo/playback.mp4) · [GIF 캡처 환경](docs/demo-capture.md)

`Python` · `Django 6.0.4` · `Django REST Framework` · `SQLite` · `Insomnia`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.05.06 ~ 2026.05.19 |
| 형태 | 개인 실습 |
| 이전 단계 | [APIView 구현](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework) |

## 무엇을 바꿨나요

| 단계 | 처리 방식 | 학습 내용 |
| --- | --- | --- |
| APIView | HTTP 메서드별 직접 구현 | 조회·검증·오류 응답의 반복 확인 |
| GenericAPIView + Mixins | 공통 조회·직렬화와 CRUD 믹스인 사용 | 필요한 동작 조합 |
| ModelViewSet + SimpleRouter | CRUD 액션과 경로 연결 | 반복 코드 정리, 커스텀 액션 확장 |

`PostViewSet`은 QuerySet과 Serializer를 지정하고, `SimpleRouter`에 `posts`를 등록해 URL을 만듭니다. 생성할 때는 `perform_create()`에서 요청한 사용자를 작성자로 저장합니다. 제목 변경은 글 한 건에 적용하는 동작이라 `@action(detail=True, methods=["PATCH"])`로 선언했습니다. [PostViewSet](blog/views.py) · [Router 등록](blog/urls.py)

## 실행 결과

로컬에서 실행해 직접 요청한 결과입니다. 조회는 로그인 없이, 생성·제목 변경·삭제는 로그인한 사용자로 보냈습니다.

<img src="docs/readme/browsable-api-list.png" width="720" alt="DRF 브라우저 화면에서 게시글 목록을 조회한 모습">

```text
GET    /api/blog/posts/                 200  []
POST   /api/blog/posts/                 201  {"id":1,"title":"ViewSet으로 작성한 글","text":"공통 CRUD와 커스텀 액션을 학습합니다.","created_date":"2026-12-15T02:51:49.865862+09:00"}
GET    /api/blog/posts/1/               200  (위와 같은 글)
PATCH  /api/blog/posts/1/title_change_A/ 200  {"id":1,"title":"A","text":"공통 CRUD와 커스텀 액션을 학습합니다.", ...}
POST   /api/blog/posts/  (로그인 없음)    403  {"detail":"Authentication credentials were not provided."}
DELETE /api/blog/posts/1/               204  (본문 없음)
```

## API

기본 URL은 `http://127.0.0.1:8000/api/blog`입니다. 루트의 `/posts/`도 같은 라우터에 연결되어 있습니다.

| 메서드 | 경로 | 내용 |
| --- | --- | --- |
| GET / POST | `/posts/` | 목록 조회 / 글 생성 |
| GET | `/posts/<pk>/` | 글 상세 |
| PUT / PATCH | `/posts/<pk>/` | 글 수정 |
| DELETE | `/posts/<pk>/` | 글 삭제 |
| PATCH | `/posts/<pk>/title_change_A/` | 제목을 `A`로 변경 |

응답 필드는 `id`, `title`, `text`, `created_date`입니다. 로그인하지 않은 사용자는 읽기만 가능합니다. 작성자만 수정·삭제하도록 제한하는 객체 권한은 구현하지 않았습니다.

## 실행 방법

Python 3.15.2에서 Django 6.0.4, Django REST Framework 3.18.3으로 아래 순서를 실행해 위 결과를 확인했습니다. 저장소에 의존성 고정 파일은 없습니다.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .\.venv\Scripts\Activate.ps1
python -m pip install "Django==6.0.4" djangorestframework
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 127.0.0.1:8000
```

`/admin/`에서 사용자를 확인할 수 있고, 브라우저 API 화면에서는 `/api-auth/login/`으로 로그인합니다. 글 생성 요청의 본문은 다음과 같습니다.

```json
{
  "title": "ViewSet으로 작성한 글",
  "text": "공통 CRUD와 커스텀 액션을 학습합니다."
}
```

## 구조

```text
├── blog/
│   ├── views.py         PostViewSet, 제목 변경 액션
│   ├── urls.py          SimpleRouter 등록
│   ├── serializers.py   PostSerializer
│   └── models.py        Post 모델
├── mysite/              프로젝트 설정, 사용자 API 라우터
├── docs/                시연 GIF·영상, 캡처 환경 설명
├── LEARNING-NOTES.md    리팩터링 과정과 요청 화면
└── manage.py
```

## 참고

- [리팩터링 과정 전체](LEARNING-NOTES.md)
- [Django REST Framework 문서](https://www.django-rest-framework.org/)
