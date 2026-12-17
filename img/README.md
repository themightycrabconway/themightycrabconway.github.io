# 菜品照片（麦尼点单页用）

1. 照片存成 JPG，横拍、正方形更好，每张 300 KB 以内。
2. 文件名 = 菜单编号或菜名，全小写，空格换成 `-`：
   - `m2.jpg`（雪蟹一磅）、`c2.jpg`（雪蟹半磅）、`a1.jpg`（hushpuppies）
   - `california-roll.jpg`、`drink.jpg`（饮料）、Mighty Combo 用 `mightycombo.jpg`
3. 把照片放进这个 `img` 文件夹，并把文件名加进 `photos.json`，例如：`["m2.jpg","a1.jpg"]`
4. 没登记在 photos.json 的照片不会显示（避免页面去找不存在的图）。
