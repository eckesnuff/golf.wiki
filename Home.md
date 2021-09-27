Welcome to the golf wiki!
sort by easiest hole

```js
Object.keys(playerData.hcp.courseStats["Kalmar Golfklubb Gamla Banan"]).map(x=>{var hole=playerData.hcp.courseStats["Kalmar Golfklubb Gamla Banan"][x];return {number: hole.number,diff:(hole.average-hole.par).toFixed(2)};}).sort((x,y)=>x.diff-y.diff)
```