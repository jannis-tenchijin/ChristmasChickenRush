# Christmas Chicken Rush / クリスマス・チキン・ラッシュ

A bilingual (English / Japanese) Christmas arcade game, built in one hour at the Tenchijin Christmas hackathon (17 December 2026).

**[▶ Play in your browser](https://jannis-tenchijin.github.io/ChristmasChickenRush/)** · **[How to play / 遊び方](https://jannis-tenchijin.github.io/ChristmasChickenRush/howto/)**

In Japan, fried chicken is the classic Christmas dinner. Play the Captain: catch chickens, carry them to Tenchijin Fried Chicken, and keep them away from the UFO.

## Play / 遊ぶ

**[▶ Play Christmas Chicken Rush / ゲームで遊ぶ](https://jannis-tenchijin.github.io/ChristmasChickenRush/)**

You can also download `index.html` and open it in any modern browser.

The one-minute how-to-play guide (Japanese) shows every rule as a looping animation of the real game: **[遊び方](https://jannis-tenchijin.github.io/ChristmasChickenRush/howto/)** (`howto/`).

## Controls / 操作

| Key | Action |
| --- | --- |
| ← → | Move / 移動 |
| ↑ | Pick up a chicken / チキンを拾う |
| ↓ | Put down, or deliver at the shop / 置く・お店で届ける |
| ← → ← → | Mash to escape the UFO beam / 連打でビームから脱出 |
| P | Pause / 一時停止 |
| M | Sound on/off / 音のオン・オフ |

Touch buttons appear on phones and tablets.

## Rules / ルール

- 90-second round. Score = customers served − chickens stolen.
- Every 5 chickens the UFO steals make the snowstorm worse.
- Santa comes twice (30–60 s and 65–80 s). His present gives a random upgrade (up to ×2 speed, up to +7 chickens), ends the storms and sends the sky into space.
- Standing under the UFO gets the Captain lifted; mash ← → to escape. If he is abducted, the game flips into **reverse mode**: you play a chicken catching little Captains and bringing them to the shop for chicken customers. Get abducted as that chicken and you are a chicken **on the run**: dodge the UFO and a computer-controlled Captain, earning +1 for every 3 seconds you stay free. If the Captain catches you, you're fried; if the UFO takes you, the round ends. / さらわれると逆転モード：チキンになってキャプテンを集めてお店へ。チキンでさらわれると、UFOとキャプテンから逃げるモードに（3秒逃げるごとに+1）。キャプテンにつかまるとフライドチキンに、UFOにさらわれるとゲーム終了。
- A slider on the start screen sets how aggressive the UFO is, from Gentle to Crazy.

The whole game is a single `index.html` with no dependencies besides a Google Font.
