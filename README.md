# test-pdf-export

<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>単語学習アプリ (No.1601 - 1800)</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #f4f6f8;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        h1 {
            color: #333;
            margin-bottom: 20px;
        }
        .container {
            width: 100%;
            max-width: 600px;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .search-box {
            width: 100%;
            padding: 10px;
            font-size: 16px;
            border: 1px solid #ccc;
            border-radius: 6px;
            box-sizing: border-box;
            margin-bottom: 15px;
        }
        .word-list {
            list-style: none;
            padding: 0;
            margin: 0;
            max-height: 500px;
            overflow-y: auto;
        }
        .word-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 10px;
            border-bottom: 1px solid #eee;
        }
        .word-item:last-child {
            border-bottom: none;
        }
        .word-num {
            font-weight: bold;
            color: #007bff;
            width: 60px;
        }
        .word-en {
            font-weight: bold;
            font-size: 1.1em;
            flex-grow: 1;
            color: #2c3e50;
        }
        .word-ja {
            color: #555;
            text-align: right;
        }
    </style>
</head>
<body>

<h1>英単語リスト (1601 - 1800)</h1>

<div class="container">
    <input type="text" id="searchInput" class="search-box" placeholder="単語や意味で検索..." onkeyup="filterWords()">
    <ul id="wordList" class="word-list"></ul>
</div>

<script>
const words = [
    { num: 1601, en: "male", ja: "男性, オス" },
    { num: 1602, en: "online", ja: "オンラインの" },
    { num: 1603, en: "safely", ja: "安全に" },
    { num: 1604, en: "campaign", ja: "宣伝活動, キャンペーン" },
    { num: 1605, en: "region", ja: "地域" },
    { num: 1606, en: "exhibition", ja: "展覧会" },
    { num: 1607, en: "force", ja: "力" },
    { num: 1608, en: "sticky", ja: "ねばねばした" },
    { num: 1609, en: "grandparent", ja: "祖父, 祖母" },
    { num: 1610, en: "cream", ja: "クリーム" },
    { num: 1611, en: "knock", ja: "ノックする" },
    { num: 1612, en: "wooden", ja: "木（製）の" },
    { num: 1613, en: "plate", ja: "（浅い）皿" },
    { num: 1614, en: "thirteen", ja: "13の, 13" },
    { num: 1615, en: "winner", ja: "勝利者" },
    { num: 1616, en: "explanation", ja: "説明" },
    { num: 1617, en: "hero", ja: "ヒーロー, 英雄" },
    { num: 1618, en: "environmental", ja: "環境の" },
    { num: 1619, en: "escape", ja: "逃げる, 脱出する" },
    { num: 1620, en: "tiny", ja: "とても小さい" },
    { num: 1621, en: "benefit", ja: "利益" },
    { num: 1622, en: "fail", ja: "失敗する" },
    { num: 1623, en: "pilot", ja: "パイロット" },
    { num: 1624, en: "rather", ja: "かなり" },
    { num: 1625, en: "route", ja: "道, 道路" },
    { num: 1626, en: "sensor", ja: "センサー" },
    { num: 1627, en: "bakery", ja: "パン屋" },
    { num: 1628, en: "operation", ja: "（機械の）操作" },
    { num: 1629, en: "craft", ja: "（特別な技術を要する）工芸" },
    { num: 1630, en: "dust", ja: "ほこり" },
    { num: 1631, en: "pie", ja: "パイ" },
    { num: 1632, en: "term", ja: "期間, 学期" },
    { num: 1633, en: "wine", ja: "ワイン" },
    { num: 1634, en: "volcano", ja: "火山" },
    { num: 1635, en: "bubble", ja: "あわ" },
    { num: 1636, en: "printer", ja: "プリンター" },
    { num: 1637, en: "beside", ja: "〜のそばに" },
    { num: 1638, en: "birth", ja: "誕生" },
    { num: 1639, en: "degree", ja: "（温度・角度などの）度" },
    { num: 1640, en: "lay", ja: "（卵）を産む" },
    { num: 1641, en: "lend", ja: "（〜に）…を貸す" },
    { num: 1642, en: "official", ja: "公式の" },
    { num: 1643, en: "approach", ja: "（〜に）近づく" },
    { num: 1644, en: "float", ja: "浮かぶ, 浮く" },
    { num: 1645, en: "include", ja: "〜を含める" },
    { num: 1646, en: "photograph", ja: "写真" },
    { num: 1647, en: "branch", ja: "枝" },
    { num: 1648, en: "discussion", ja: "議論" },
    { num: 1649, en: "waiter", ja: "ウェーター" },
    { num: 1650, en: "handmade", ja: "手作りの" },
    { num: 1651, en: "shelter", ja: "避難所" },
    { num: 1652, en: "signal", ja: "信号, 合図" },
    { num: 1653, en: "trumpet", ja: "トランペット" },
    { num: 1654, en: "drill", ja: "きり, ドリル, 訓練" },
    { num: 1655, en: "hurricane", ja: "ハリケーン" },
    { num: 1656, en: "brave", ja: "勇敢な" },
    { num: 1657, en: "deeply", ja: "深く" },
    { num: 1658, en: "fourteen", ja: "14の, 14" },
    { num: 1659, en: "remove", ja: "〜を取り除く" },
    { num: 1660, en: "blow", ja: "（風が）吹く" },
    { num: 1661, en: "apartment", ja: "アパート" },
    { num: 1662, en: "audience", ja: "聴衆, 観客" },
    { num: 1663, en: "corn", ja: "トウモロコシ" },
    { num: 1664, en: "ourselves", ja: "私たち自身（を［に］）" },
    { num: 1665, en: "recent", ja: "最近の" },
    { num: 1666, en: "worst", ja: "最も悪い, 最も悪く" },
    { num: 1667, en: "Dutch", ja: "オランダ人［語］の" },
    { num: 1668, en: "grain", ja: "穀物, 粒" },
    { num: 1669, en: "lemon", ja: "レモン" },
    { num: 1670, en: "refuse", ja: "〜を拒む" },
    { num: 1671, en: "arrange", ja: "〜をきちんと整える" },
    { num: 1672, en: "café", ja: "カフェ, 喫茶店" },
    { num: 1673, en: "fence", ja: "さく, フェンス" },
    { num: 1674, en: "greenhouse", ja: "温室" },
    { num: 1675, en: "organization", ja: "組織" },
    { num: 1676, en: "inch", ja: "インチ" },
    { num: 1677, en: "none", ja: "だれも〜ない, 何も〜ない" },
    { num: 1678, en: "purse", ja: "さいふ, 小銭入れ" },
    { num: 1679, en: "fee", ja: "料金, 報酬" },
    { num: 1680, en: "horn", ja: "角, ホルン" },
    { num: 1681, en: "exploration", ja: "探検" },
    { num: 1682, en: "refugee", ja: "難民" },
    { num: 1683, en: "colorful", ja: "色彩に富んだ" },
    { num: 1684, en: "bar", ja: "棒, 酒場" },
    { num: 1685, en: "disagree", ja: "意見が合わない" },
    { num: 1686, en: "Italian", ja: "イタリア人［語］, イタリア（人［語］）の" },
    { num: 1687, en: "roof", ja: "屋根" },
    { num: 1688, en: "German", ja: "ドイツ人［語］, ドイツ（人［語］）の" },
    { num: 1689, en: "title", ja: "（書物・絵・劇などの）題名" },
    { num: 1690, en: "chef", ja: "料理長" },
    { num: 1691, en: "equal", ja: "等しい, 平等の" },
    { num: 1692, en: "honest", ja: "正直な" },
    { num: 1693, en: "impression", ja: "印象, 感動" },
    { num: 1694, en: "population", ja: "人口" },
    { num: 1695, en: "reporter", ja: "記者" },
    { num: 1696, en: "salad", ja: "サラダ" },
    { num: 1697, en: "single", ja: "たった1つ［1人］の, 1人用の" },
    { num: 1698, en: "bend", ja: "〜を曲げる, 曲がる" },
    { num: 1699, en: "emergency", ja: "非常事態" },
    { num: 1700, en: "value", ja: "価値, 価格" },
    { num: 1701, en: "further", ja: "さらに遠くへ, さらなる" },
    { num: 1702, en: "female", ja: "女性, メス" },
    { num: 1703, en: "smooth", ja: "なめらかな" },
    { num: 1704, en: "gently", ja: "優しく, 静かに" },
    { num: 1705, en: "leader", ja: "指導者, リーダー" },
    { num: 1706, en: "stadium", ja: "競技場, スタジアム" },
    { num: 1707, en: "law", ja: "法律" },
    { num: 1708, en: "threaten", ja: "〜を脅かす" },
    { num: 1709, en: "relative", ja: "親戚, 相対的な" },
    { num: 1710, en: "sauce", ja: "ソース" },
    { num: 1711, en: "strike", ja: "〜を打つ, ストライク" },
    { num: 1712, en: "plastic", ja: "プラスチックの" },
    { num: 1713, en: "bowl", ja: "どんぶり, ボウル" },
    { num: 1714, en: "fifteen", ja: "15の, 15" },
    { num: 1715, en: "champion", ja: "優勝者, チャンピオン" },
    { num: 1716, en: "instruction", ja: "指示, 指導" },
    { num: 1717, en: "villain", ja: "悪役, 悪者" },
    { num: 1718, en: "global", ja: "地球規模の, 全体的な" },
    { num: 1719, en: "avoid", ja: "〜を避ける" },
    { num: 1720, en: "huge", ja: "巨大な" },
    { num: 1721, en: "advantage", ja: "有利な点, 利点" },
    { num: 1722, en: "succeed", ja: "成功する" },
    { num: 1723, en: "captain", ja: "キャプテン, 船長" },
    { num: 1724, en: "quite", ja: "かなり, まったく" },
    { num: 1725, en: "highway", ja: "幹線道路, 高速道路" },
    { num: 1726, en: "device", ja: "装置, 機器" },
    { num: 1727, en: "grocery", ja: "食料雑貨店, 食料品" },
    { num: 1728, en: "process", ja: "過程, プロセス" },
    { num: 1729, en: "skill", ja: "技術, 技能" },
    { num: 1730, en: "dirt", ja: "泥, 汚れ" },
    { num: 1731, en: "cake", ja: "ケーキ" },
    { num: 1732, en: "period", ja: "期間, 時代" },
    { num: 1733, en: "beer", ja: "ビール" },
    { num: 1734, en: "earthquake", ja: "地震" },
    { num: 1735, en: "foam", ja: "泡, フォーム" },
    { num: 1736, en: "scanner", ja: "スキャナー" },
    { num: 1737, en: "behind", ja: "〜の後ろに" },
    { num: 1738, en: "death", ja: "死" },
    { num: 1739, en: "level", ja: "水準, レベル" },
    { num: 1740, en: "hatch", ja: "（卵が）かえる" },
    { num: 1741, en: "borrow", ja: "〜を借りる" },
    { num: 1742, en: "formal", ja: "正式の, フォーマルな" },
    { num: 1743, en: "reach", ja: "〜に達する, 手を伸ばす" },
    { num: 1744, en: "sink", ja: "沈む" },
    { num: 1745, en: "contain", ja: "〜を含む" },
    { num: 1746, en: "image", ja: "画像, 印象" },
    { num: 1747, en: "root", ja: "根, 根本" },
    { num: 1748, en: "debate", ja: "討論, 議論" },
    { num: 1749, en: "staff", ja: "職員, スタッフ" },
    { num: 1750, en: "custom-made", ja: "注文で作られた" },
    { num: 1751, en: "bunker", ja: "避難壕, バンカー" },
    { num: 1752, en: "mark", ja: "印, マーク" },
    { num: 1753, en: "flute", ja: "フルート" },
    { num: 1754, en: "exercise", ja: "運動, 練習" },
    { num: 1755, en: "typhoon", ja: "台風" },
    { num: 1756, en: "fearless", ja: "恐れを知らない" },
    { num: 1757, en: "strongly", ja: "強く" },
    { num: 1758, en: "sixteen", ja: "16の, 16" },
    { num: 1759, en: "delete", ja: "〜を削除する" },
    { num: 1760, en: "gust", ja: "突風" },
    { num: 1761, en: "condo", ja: "分譲マンション" },
    { num: 1762, en: "crowd", ja: "群衆, 人ごみ" },
    { num: 1763, en: "wheat", ja: "小麦" },
    { num: 1764, en: "itself", ja: "それ自体" },
    { num: 1765, en: "lately", ja: "最近, 近頃" },
    { num: 1766, en: "terrible", ja: "恐ろしい, ひどい" },
    { num: 1767, en: "French", ja: "フランスの, フランス語" },
    { num: 1768, en: "crop", ja: "農作物" },
    { num: 1769, en: "lime", ja: "ライム" },
    { num: 1770, en: "reject", ja: "〜を拒絶する" },
    { num: 1771, en: "organize", ja: "〜を組織する, 整理する" },
    { num: 1772, en: "diner", ja: "食堂, 大衆食堂" },
    { num: 1773, en: "wall", ja: "壁" },
    { num: 1774, en: "nursery", ja: "温室, 育児室" },
    { num: 1775, en: "association", ja: "協会, 組織" },
    { num: 1776, en: "meter", ja: "メートル" },
    { num: 1777, en: "nobody", ja: "だれも〜ない" },
    { num: 1778, en: "wallet", ja: "財布" },
    { num: 1779, en: "cost", ja: "費用, 価格" },
    { num: 1780, en: "antler", ja: "（鹿などの）角" },
    { num: 1781, en: "discovery", ja: "発見" },
    { num: 1782, en: "exile", ja: "亡命者, 追放" },
    { num: 1783, en: "vibrant", ja: "活気に満ちた, 鮮やかな" },
    { num: 1784, en: "rod", ja: "棒, 竿" },
    { num: 1785, en: "differ", ja: "異なる" },
    { num: 1786, en: "Spanish", ja: "スペインの, スペイン語" },
    { num: 1787, en: "ceiling", ja: "天井" },
    { num: 1788, en: "Russian", ja: "ロシアの, ロシア語" },
    { num: 1789, en: "caption", ja: "字幕, 見出し" },
    { num: 1790, en: "cook", ja: "料理人, 調理する" },
    { num: 1791, en: "same", ja: "同じ" },
    { num: 1792, en: "sincere", ja: "誠実な" },
    { num: 1793, en: "impact", ja: "衝撃, 影響" },
    { num: 1794, en: "inhabitant", ja: "住民" },
    { num: 1795, en: "journalism", ja: "報道, ジャーナリズム" },
    { num: 1796, en: "soup", ja: "スープ" },
    { num: 1797, en: "individual", ja: "個人の, 個々人の" },
    { num: 1798, en: "twist", ja: "〜をねじる, ねじれ" },
    { num: 1799, en: "crisis", ja: "危機" },
    { num: 1800, en: "solution", ja: "解決策" }
];

function renderWords(data) {
    const listElement = document.getElementById('wordList');
    listElement.innerHTML = '';
    data.forEach(item => {
        const li = document.createElement('li');
        li.className = 'word-item';
        li.innerHTML = `
            <span class="word-num">No.${item.num}</span>
            <span class="word-en">${item.en}</span>
            <span class="word-ja">${item.ja}</span>
        `;
        listElement.appendChild(li);
    });
}

function filterWords() {
    const query = document.getElementById('searchInput').value.toLowerCase();
    const filtered = words.filter(item => 
        item.en.toLowerCase().includes(query) || 
        item.ja.includes(query) ||
        item.num.toString().includes(query)
    );
    renderWords(filtered);
}

// 初期表示
renderWords(words);
</script>

</body>
</html>
