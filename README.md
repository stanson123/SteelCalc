# SteelCalc · 钢材理重计算器

Download [index.html](./index.html) using **Download raw file** and open it in a browser. No installation, network access or account required.

下载 index.html 后用浏览器打开。切换语言、逐行添加规格，点击 Excel 导出即可保存清单。刷新页面会清空数据。

## Calculation / 计算

Dimensions in mm, length in m, density 7,850 kg/m³. Mass in kg = area × length × quantity × 0.00785. Totals use unrounded values.

| Section | Area (mm²) |
| --- | --- |
| Plate 钢板 | width × thickness |
| Round tube 圆管 | π × wall × (OD − wall) |
| Angle 角钢 | (leg A + leg B − thickness) × thickness |
| H-beam H 型钢 | 2 × width × flange + (height − 2 × flange) × web |

Example / 示例：1000 × 10 mm steel plate, 2 m long, 3 pieces → 471 kg.

Estimates exclude fillets, taper, coatings and tolerances. Use mill tables or measured weights for settlement. Excel export uses SpreadsheetML 2003 (.xml).

未计圆角、斜度、镀层及公差。结算请以约定的钢厂理重表或实重为准。导出的 XML 文件可用 Excel 打开。

## Contributing

Please include the input dimensions, expected mass and calculation method when reporting discrepancies. MIT license.
