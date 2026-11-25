# 매크로와 API

월드가 준비되면 모두 `game.rutzShop`에 있습니다.

## 창 열기
```js
game.rutzShop.open("대장간");      // 이름이나 id(또는 액터)로 상점 열기; 없으면 상점 목록
game.rutzShop.manager();            // 상점 목록
game.rutzShop.edit(actor);          // 상점 편집 (GM)
game.rutzShop.durability();         // 내구도 창 (PF2e, GM)
game.rutzShop.packs();              // 컴펜디움 고르기 (GM)
```

## 상점
```js
game.rutzShop.shops();                            // 모든 상점 액터
game.rutzShop.invite(shop);                       // 채팅에 초대장 올리기
await game.rutzShop.setOpen(shop, false);         // 문 닫기 (true: 영업 시작)
await game.rutzShop.restock(shop, 1);             // N번 재입고
await game.rutzShop.restockAll(1);                // 모든 상점
const shop = await game.rutzShop.create({ name: "대장간" });
await game.rutzShop.fill(shop, "arms", 5);        // 파티 레벨 5로 템플릿 채우기 (PF2e)
```
템플릿 키: `general`, `arms`, `alchemist`, 그리고 직접 만든 것. `game.rutzShop.templates()`로 볼 수 있습니다.

## 파일
```js
const data = game.rutzShop.exportShop(shop);      // 상점 하나를 객체로
await game.rutzShop.importShop(data);             // → 새로 만든 상점 액터들
```

## 그 밖에
- `game.rutzShop.party()` — 상점이 쓰는 파티 레벨과 인원.
- `game.rutzShop.config(shop)` — 상점 설정 객체.
