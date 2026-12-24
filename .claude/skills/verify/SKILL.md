---
name: verify
description: 水彩日記の公開ページ（サポート・プライバシーポリシー・config.json）を変えたとき、PR に出す前とマージのあとに確かめる手順。
---

# 水彩日記の公開ページの確認手順

`main` に入ると、そのまま本番に出る。確かめていないことは「未確認」と書く。プログラムのテストは無いので、下の自動の点検と、目で見る確認で確かめる。

## 1. 自動の点検（倉庫の一番上で）
```bash
python3 - <<'PY'
import json, pathlib, re
bad = []
c = json.load(open("config.json", encoding="utf-8"))
if not re.fullmatch(r"\d+(\.\d+)*", c.get("minVersion", "")): bad.append("config.json: minVersion の形")
ids = [n.get("id") for n in c.get("notices", [])]
if len(ids) != len(set(ids)): bad.append("config.json: お知らせの id が重なっている")
for n in c.get("notices", []):
    if not n.get("id") or not n.get("body"): bad.append("config.json: お知らせに id か body が無い")
    if n.get("until") and not re.fullmatch(r"\d{4}-\d{2}-\d{2}", n["until"]): bad.append("config.json: until の形")
for need in ("index.html", "privacy/index.html", "style.css"):
    if not pathlib.Path(need).is_file(): bad.append(f"{need} が無い（アプリが開く住所）")
for f in pathlib.Path(".").rglob("*.html"):
    t = f.read_text(encoding="utf-8")
    for word in ("<script", "<form", "<iframe"):
        if word in t: bad.append(f"{f}: {word} がある（集めない約束）")
    for word in ('lang="ja"', 'name="viewport"', "<title>"):
        if word not in t: bad.append(f"{f}: {word} が無い")
    for u in re.findall(r'(?:href|src)="([^"]+)"', t):
        if u.startswith("mailto:"):
            if u != "mailto:llc.yutaka2025@gmail.com": bad.append(f"{f}: 宛先が違う {u}")
        elif re.match(r"https?://", u): print("外へのリンク（目で確かめる）:", f, u)
        elif not u.startswith("#"):
            p = (f.parent / u.split("#")[0])
            if not (p / "index.html" if u.split("#")[0].endswith("/") else p).is_file(): bad.append(f"{f}: 切れたリンク {u}")
print("\n".join(bad) or "OK")
PY
```
`OK` 以外が出たら直す。変えたのが文書（`docs/`・`CLAUDE.md`・`.claude/`）だけなら、ここまでと 4 でよい。

## 2. 目で見る
```bash
python3 -m http.server 8000   # 別の画面で動かし、http://localhost:8000/ を開く。終わったら止める
```
- [ ] 幅 320・390・1280 で、横にはみ出さない。長いメールアドレスや表も切れない
- [ ] 端末が暗い設定でも、明るい地のまま読める
- [ ] 文字を200%に拡大しても読める
- [ ] 全部のリンクを押し、行って戻れる
- [ ] 見た目を変えたときは、前と後の比べ画像を1枚。決めるのはオーナー

保存・送信・入力欄が無いページなので、「二重に送られないか」「入力が消えないか」は対象外。フォームを足すなら、先に `docs/SECURITY.md` を見直す。

## 3. 中身がアプリと合っているか
公開中のアプリと照らす。アプリの倉庫が手元に無いときは「未確認」と書く。
- [ ] アプリが開く住所（`/`・`/privacy/`・`/config.json`）が変わっていない
- [ ] 質問の答え、ボタンやタブの名前、値段と無料の範囲が、公開中の版と同じ
- [ ] 審査の4点：記録の消し方（アカウントは無い）、AI を使っていないこと、保存先と送り先、課金の説明
- [ ] ポリシーを変えたら、改定日を足した
- [ ] `minVersion` が、App Store に出ている版より新しくない

## 4. 公開してよい中身か
- [ ] 鍵、個人の情報、公開前の機能、社内の話、個人のパソコンの中の場所が、差分に無い（`git diff origin/main`）

## 5. マージのあと（オーナーの OK でマージされてから）
GitHub Pages に出るまで、数分かかることがある。
```bash
B=https://tahirnyo9151-svg.github.io/ourcolor-web
for p in "" privacy/ config.json; do curl -s -o /dev/null -w "%{http_code} $p\n" "$B/$p"; done   # 全部 200
curl -s "$B/config.json" | python3 -m json.tool
```
クラウドの作業場所では、この住所への通信が止められていることがある。そのときは「本番は未確認」と書き、スマホで開いて見てもらう。
アプリからも、サポートとポリシーを開いて確かめる。

## 報告
「通ったこと／通らなかったこと／未確認」を書く。動かしたサーバーを止め、撮った画像を消す。
