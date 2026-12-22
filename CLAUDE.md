Project: Matchaness. by ss — back-office web app for a homemade iced matcha shop (Hat Yai).
Single file: index.html (vanilla HTML/CSS/JS, no build). UI language: Thai.

Tabs: รายรับรายจ่าย (ledger) · สรุปออเดอร์ (order text + copy + save as income)
· เมนู (menu, photo, options with price + recipe) · ต้นทุน & ตั้งราคา (ingredients, packaging set, price calculator)

Data layer: Claude artifact db via `await claude.use("db")`
Collections: ledger {date,type:'in'|'out',cat,desc,amount,note,ts}
 menus {name,desc,img(dataURL),active,variants:[{label,price,recipe:[{ing,qty}]}]}
 ingredients {name,price,size,unit,note}  snippets {title,text}
 settings/main {shop,places,sweets,margin,round,catsIn,catsOut,pack,tpl,itemTpl,shipTpl}
Cost/cup = Σ qty × (price/size) + packaging set; suggested price = cost / (1 − margin%), rounded up.
