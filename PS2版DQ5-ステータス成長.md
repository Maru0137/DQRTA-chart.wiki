# PS2版DQ5 ステータス成長
## 成長テーブル展開処理
パーティメンバーレベルごとの成長

## 成長値決定処理

```rust
enum StatusKind {
    MaxHP,
    MaxMP,
    Pow,
    Spd,
    Int,
    Lck,
    Def,
}

fn growth(prev: u32, kind: StatusKind) -> u32 {
    let offset = 4 + (kind as usize);
    let expected = table.iter().fold(0, |sum, &entry| sum + entry.get(kind));


}
```



