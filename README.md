# RankVault-HashMap-cache-Mocking-xato-holatlari-bilan-
Quyida **RankVault** loyihasi uchun talab etilgan modullar (`app/cache.py`, `app/notifications.py`), FastAPI/endpoint integratsiyasi va `unittest.mock.patch` orqali yozilgan testlar (`tests/test_notifications.py`) keltirilgan.

---

### Loyiha tuzilmasi

```text
rankvault/
├── app/
│   ├── __init__.py
│   ├── cache.py
│   ├── notifications.py
│   └── main.py
└── tests/
    ├── __init__.py
    └── test_notifications.py

```

---

### 1. `app/cache.py` — `RankCache` (`O(1)` HashMap kesh)

Python'dagi `dict` o‘rtacha holda `O(1)` vaqt murakkabligida qo‘shish, yangilash, o‘chirish va o‘qish imkonini beradi.

```python
from __future__ import annotations

from typing import Iterable


class RankCache:
    """Foydalanuvchi nomi (username) -> o'rin (rank) xaritasi uchun O(1) kesh."""

    def __init__(self, initial_ranks: dict[str, int] | None = None) -> None:
        self._ranks: dict[str, int] = dict(initial_ranks) if initial_ranks else {}

    def get(self, username: str) -> int | None:
        """Foydalanuvchi o'rnini O(1) vaqtda qaytaradi (topilmasa None)."""
        return self._ranks.get(username)

    def set(self, username: str, rank: int) -> None:
        """Foydalanuvchi o'rnini saqlaydi yoki yangilaydi."""
        self._ranks[username] = rank

    def delete(self, username: str) -> bool:
        """Foydalanuvchini keshdan o'chiradi; mavjud bo'lsa True qaytaradi."""
        return self._ranks.pop(username, None) is not None

    def bulk_update(self, ranks: Iterable[tuple[str, int]]) -> None:
        """Bir nechta (username, rank) juftlikni yangilaydi."""
        for username, rank in ranks:
            self._ranks[username] = rank

    def clear(self) -> None:
        """Keshni tozalaydi."""
        self._ranks.clear()

    def top_n(self, n: int = 10) -> list[tuple[str, int]]:
        """Eng yuqori n ta o'rinni (1 = eng yuqori) tartiblab qaytaradi."""
        if n <= 0:
            return []
        sorted_items = sorted(self._ranks.items(), key=lambda item: item[1])
        return sorted_items[:n]

    def __contains__(self, username: str) -> bool:
        return username in self._ranks

    def __len__(self) -> int:
        return len(self._ranks)

```

---

### 2. `app/notifications.py` — Xavfsiz xabarnoma yuborish

Tashqi xabar xizmati (`send_top_10_notification`) tarmoq uzilishi, `TimeoutError` yoki boshqa xatolik qaytarsa ham `notify_top_10_safe()` xatoni `try/except` ichida ushlab qoladi va `False` qaytaradi.

```python
from __future__ import annotations

import logging
from typing import Sequence

logger = logging.getLogger(__name__)


def send_top_10_notification(top_players: Sequence[tuple[str, int]]) -> bool:
    """Tashqi xabar xizmati (masalan, webhook/push/SMS API)."""
    raise NotImplementedError("Tashqi xabar xizmati ulanmagan yoki mock qilinishi kerak.")


def notify_top_10_safe(top_players: Sequence[tuple[str, int]]) -> bool:
    """Top-10 xabarnomasini xatosiz yuborishga urinadi.

    Muvaffaqiyatli bo'lsa True, har qanday xato yoki timeout yuz bersa False qaytaradi.
    """
    try:
        result = send_top_10_notification(top_players)
        return bool(result) if result is not None else True
    except Exception as exc:
        logger.warning("Top-10 xabarnomasini yuborishda xatolik yuz berdi: %s", exc)
        return False

```

---

### 3. `app/main.py` — `POST /scores` va reytingni yangilash

Ball saqlangach reytinglar qayta hisoblanadi, `RankCache` yangilanadi va `notify_top_10_safe()` chaqiriladi. Xabarnoma xizmati xato qaytarsa ham asosiy operatsiya uzilmaydi va `201 Created` qaytariladi.

```python
from __future__ import annotations

from fastapi import FastAPI, status
from pydantic import BaseModel, Field

from app.cache import RankCache
from app.notifications import notify_top_10_safe

app = FastAPI(title="RankVault")

# Ilova holati (testlarda qayta o'rnatish yoki almashtirish uchun qulay)
scores_db: dict[str, int] = {}
rank_cache = RankCache()


class ScoreCreate(BaseModel):
    username: str = Field(..., min_length=1, max_length=64)
    score: int = Field(..., ge=0)


def recalculate_ranks() -> None:
    """Ballar asosida o'rinlarni (1 = eng yuqori ball) hisoblaydi va keshga yozadi."""
    ordered = sorted(scores_db.items(), key=lambda item: (-item[1], item[0]))
    updated: dict[str, int] = {
        username: idx for idx, (username, _) in enumerate(ordered, start=1)
    }
    rank_cache.clear()
    rank_cache.bulk_update(updated.items())


@app.post("/scores", status_code=status.HTTP_201_CREATED)
def create_score(payload: ScoreCreate) -> dict:
    scores_db[payload.username] = payload.score
    recalculate_ranks()

    top_10 = rank_cache.top_n(10)
    notified = notify_top_10_safe(top_10)

    return {
        "username": payload.username,
        "score": payload.score,
        "rank": rank_cache.get(payload.username),
        "notified": notified,
    }

```

---

### 4. `tests/test_notifications.py` — `@patch` testlari

Quyidagi test faylida:

1. `RankCache` ning `O(1)` ishlashi va natijalari tekshiriladi.
2. `notify_top_10_safe()` uchun **muvaffaqiyat** va **xato / TimeoutError** holatlari **alohida** `@patch` bilan sinovdan o‘tkaziladi.
3. `POST /scores` endpointida xabarnoma xizmati `TimeoutError` yoki `RuntimeError` bersa ham ball saqlanishi, kesh yangilanishi va `201` status kodi qaytishi tasdiqlanadi.

```python
from __future__ import annotations

from unittest.mock import patch

import pytest
from fastapi.testclient import TestClient

from app import main
from app.cache import RankCache
from app.notifications import notify_top_10_safe


@pytest.fixture(autouse=True)
def reset_state() -> None:
    """Har bir test oldidan holatni tozalaydi."""
    main.scores_db.clear()
    main.rank_cache.clear()


def test_rank_cache_o1_lookup_and_updates() -> None:
    cache = RankCache({"ali": 1, "vali": 2})
    assert cache.get("ali") == 1
    assert cache.get("vali") == 2
    assert cache.get("noma_lum") is None

    cache.set("ali", 3)
    assert cache.get("ali") == 3

    assert cache.delete("vali") is True
    assert cache.get("vali") is None
    assert cache.delete("vali") is False


@patch("app.notifications.send_top_10_notification", return_value=True)
def test_notify_top_10_safe_success(mock_send) -> None:
    top_players = [("ali", 1), ("vali", 2)]

    result = notify_top_10_safe(top_players)

    assert result is True
    mock_send.assert_called_once_with(top_players)


@patch(
    "app.notifications.send_top_10_notification",
    side_effect=TimeoutError("Notification service timed out"),
)
def test_notify_top_10_safe_timeout_returns_false(mock_send) -> None:
    top_players = [("ali", 1)]

    result = notify_top_10_safe(top_players)

    assert result is False
    mock_send.assert_called_once_with(top_players)


@patch(
    "app.main.notify_top_10_safe",
    side_effect=RuntimeError("Unexpected notification crash"),
)
def test_post_scores_still_saves_and_returns_201_when_notify_fails(
    mock_notify_safe,
) -> None:
    client = TestClient(main.app)

    response = client.post("/scores", json={"username": "zafar", "score": 250})

    assert response.status_code == 201
    body = response.json()
    assert body["username"] == "zafar"
    assert body["score"] == 250
    assert body["rank"] == 1
    assert main.scores_db["zafar"] == 250
    assert main.rank_cache.get("zafar") == 1
    mock_notify_safe.assert_called_once()


@patch(
    "app.notifications.send_top_10_notification",
    side_effect=TimeoutError("Gateway timeout"),
)
def test_post_scores_end_to_end_with_service_timeout_returns_201(
    mock_send,
) -> None:
    client = TestClient(main.app)

    response = client.post("/scores", json={"username": "madina", "score": 500})

    assert response.status_code == 201
    body = response.json()
    assert body["username"] == "madina"
    assert body["score"] == 500
    assert body["rank"] == 1
    assert body["notified"] is False
    assert main.scores_db["madina"] == 500
    assert main.rank_cache.get("madina") == 1
    mock_send.assert_called_once_with([("madina", 1)])

```

---

### Testlarni ishga tushirish

```bash
pip install fastapi pydantic pytest httpx
pytest -v

```

Agar loyihangizda ma’lumotlar bazasi (masalan, SQLAlchemy yoki async DB) yoki boshqa web framework (Flask/Django) ishlatilayotgan bo‘lsa, shu qismini aytsangiz kodni shunga moslab beraman.
