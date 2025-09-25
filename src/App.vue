<script setup lang="ts">
import {type Ref, ref} from "vue";

type CellDef = {
  x: number,
  y: number,
  around: number,
  //
  open: boolean,
  mine: boolean,
  flag: boolean,
  check: boolean,
  discover: boolean,//中键的那个自动打开
  explode: boolean,
};
//
const conf = ref({
  width: 10,
  height: 10,
  mine: 5,
});
const game = ref({
  //waiting gaming failed success
  status: 'waiting',
  flagged: 0,
  //
  timer: 0,
  timeStart: 0,
  timeArr: [0, 0, 0,],
  timeStr: ['00', '00', '00',],
});
const area: Ref<CellDef[][]> = ref([]);

function initGame() {
  if (game.value.timer) clearInterval(game.value.timer);
  game.value.status = 'waiting';
  game.value.flagged = 0;
  game.value.timeStart = 0;
  game.value.timeArr = [0, 0, 0,];
  game.value.timeStr = ['00', '00', '00',];
  //
  area.value = [];
  //
  let nArea = buildArea(conf.value.width * 1, conf.value.height * 1);
  setMine(nArea, conf.value.width * 1, conf.value.height * 1, conf.value.mine * 1);
  area.value = nArea;
}

function buildArea(w: number, h: number): CellDef[][] {
  const area: CellDef[][] = [];
  for (let y = 0; y < h; y++) {
    const row = [];
    for (let x = 0; x < w; x++) {
      row.push({
        x: x,
        y: y,
        around: 0,
        open: false,
        mine: false,
        hit: false,
        flag: false,
        check: false,
        discover: false,
        explode: false,
      });
    }
    area.push(row);
  }
  return area;
}

function setMine(area: CellDef[][], w: number, h: number, n: number) {
  for (let i1 = 0; i1 < n; i1++) {
    const x = Math.floor(Math.random() * w);
    const y = Math.floor(Math.random() * h);
    if (area[y][x].mine) {
      n += 1;
      continue;
    }
    area[y][x].mine = true;
    //
    for (let ox = -1; ox <= 1; ox++) {
      for (let oy = -1; oy <= 1; oy++) {
        if (ox === 0 && oy === 0) continue;
        if (!area[y + oy]) continue;
        if (!area[y + oy][x + ox]) continue;
        area[y + oy][x + ox].around += 1;
      }
    }
  }
  // console.info(area);
  return area;
}

function pointerDownEvt(e: PointerEvent) {
  // console.info(e);
  const target = e.target as HTMLElement;
  if (!target) return;
  //
  if (!target.dataset) return;
  if (!target.dataset['x']) return;
  const x = parseInt(target.dataset['x'] as string);
  if (!target.dataset['y']) return;
  const y = parseInt(target.dataset['y'] as string);
  //
  e.preventDefault();
  e.stopPropagation();
  const cell = area.value[y][x];
  switch (e.button) {
    case 1:
      actDiscover(x, y);
      break;
  }
}

function pointerMoveEvt(e: PointerEvent) {
  // console.info(e);
  // console.info(e.target);
}

function pointerUpEvt(e: PointerEvent) {
  // console.info(e);
  const target = e.target as HTMLElement;
  if (!target) return;
  //
  if (!target.dataset) return;
  if (!target.dataset['x']) return;
  const x = parseInt(target.dataset['x'] as string);
  if (!target.dataset['y']) return;
  const y = parseInt(target.dataset['y'] as string);
  //
  if (game.value.status === 'failed') return;
  if (game.value.status === 'success') return;
  //
  e.preventDefault();
  e.stopPropagation();
  startTimer();
  const cell = area.value[y][x];
  switch (e.button) {
    case 0:
      if (cell.open) return;
      if (cell.flag) return;
      cell.open = true;
      if (cell.mine) {
        cell.explode = true;
        actFail();
      } else if (cell.around) {
      } else {
        const empAreaSet = new Set<string>();
        actOpen(x, y, empAreaSet);
      }
      break;
    case 1:
      cancelDiscover();
      break;
    case 2:
      if (cell.open) return;
      if (cell.flag) {
        cell.flag = false;
        cell.check = true;
      } else if (cell.check) {
        cell.flag = false;
        cell.check = false;
      } else {
        cell.flag = true;
        cell.check = false;
      }
      break;
  }
  checkComplete();
}

function actFail() {
  for (let y = 0; y < area.value.length; y++) {
    for (let x = 0; x < area.value[y].length; x++) {
      const cell = area.value[y][x];
      if (cell.flag) {
        continue;
      }
      cell.open = true;
    }
  }
  game.value.status = 'failed';
  stopTimer();
}

function actOpen(x: number, y: number, areaSet: Set<string>) {
  for (let ox = -1; ox <= 1; ox++) {
    for (let oy = -1; oy <= 1; oy++) {
      if (ox === 0 && oy === 0) continue;
      const tx = x + ox;
      const ty = y + oy;
      if (!area.value[ty]) continue;
      if (!area.value[ty][tx]) continue;
      //
      const cellKey = tx + '_' + ty;
      if (areaSet.has(cellKey)) continue;
      //
      const cell = area.value[ty][tx];
      if (cell.flag) continue
      //
      cell.open = true;
      areaSet.add(cellKey);
      //
      if (!cell.around) {
        actOpen(tx, ty, areaSet);
      }
    }
  }
}

function actDiscover(x: number, y: number) {
  //
  for (let ox = -1; ox <= 1; ox++) {
    for (let oy = -1; oy <= 1; oy++) {
      const tx = x + ox;
      const ty = y + oy;
      if (!area.value[ty]) continue;
      if (!area.value[ty][tx]) continue;
      const cell = area.value[ty][tx];
      cell.discover = true;
    }
  }
  //如果当前格子 周边未标记的格子数量+棋子数量 等于 当前格子的周边雷数，自动标棋
  const curCell = area.value[y][x];
  if (curCell.open && curCell.around) {
    const aroundCellLs = [];
    for (let ox = -1; ox <= 1; ox++) {
      for (let oy = -1; oy <= 1; oy++) {
        if (ox === 0 && oy === 0) continue;
        const tx = x + ox;
        const ty = y + oy;
        if (!area.value[ty]) continue;
        if (!area.value[ty][tx]) continue;
        const cell = area.value[ty][tx];
        aroundCellLs.push(cell);
      }
    }
    let closeCellCount = 0;
    for (let i1 = 0; i1 < aroundCellLs.length; i1++) {
      if (!aroundCellLs[i1].open) closeCellCount += 1;
    }
    if (curCell.around == closeCellCount) {
      for (let i1 = 0; i1 < aroundCellLs.length; i1++) {
        if (!aroundCellLs[i1].open) aroundCellLs[i1].flag = true;
      }
    }
  }
  //
}

function cancelDiscover() {
  for (let y = 0; y < area.value.length; y++) {
    for (let x = 0; x < area.value[y].length; x++) {
      const cell = area.value[y][x];
      cell.discover = false;
    }
  }
}

function checkComplete() {
  if (game.value.status != 'gaming') return;
  const mineCount = conf.value.mine;
  const cellCount = conf.value.width * conf.value.height;
  const toOpen = cellCount - mineCount;
  let opened = 0;
  //
  for (let y = 0; y < area.value.length; y++) {
    for (let x = 0; x < area.value[y].length; x++) {
      const cell = area.value[y][x];
      if (cell.open) opened += 1;
    }
  }
  if (opened < toOpen) return;
  game.value.status = 'success';
  for (let y = 0; y < area.value.length; y++) {
    for (let x = 0; x < area.value[y].length; x++) {
      const cell = area.value[y][x];
      if (cell.mine) cell.flag = true;
    }
  }
  stopTimer();
}

function startTimer() {
  if (game.value.status != 'waiting') return;
  if (game.value.timer) clearInterval(game.value.timer);
  //
  game.value.timeStart = new Date().valueOf();
  game.value.timer = setInterval(() => {
    const curVal = new Date().valueOf();
    const delta = Math.floor((curVal - game.value.timeStart) / 1000);
    //
    const timeArr = [0, 0, 0,];
    timeArr[0] = Math.floor(delta / 60 / 60);
    timeArr[1] = Math.floor(delta / 60 % 60);
    timeArr[2] = Math.floor(delta % 60);
    game.value.timeArr = timeArr;
    //
    const timeStr = ['00', '00', '00',];
    for (let i1 = 0; i1 < 3; i1++) {
      timeStr[i1] = timeArr[i1] < 10 ? '0' + timeArr[i1] : '' + timeArr[i1];
    }
    game.value.timeStr = timeStr;
  }, 200);
  game.value.status = 'gaming';
}

function stopTimer() {
  clearInterval(game.value.timer);
  game.value.timeStart = 0;
}

initGame();

</script>

<template>
  <div id="menu">
    <div class="config">
      <label>
        <span>W:</span>
        <input type="text" v-model="conf.width">
      </label>
      <label>
        <span>H:</span>
        <input type="text" v-model="conf.height">
      </label>
      <label>
        <span>M:</span>
        <input type="text" v-model="conf.mine">
      </label>
    </div>
    <button @click="initGame">
      <template v-if="game.status==='waiting'">Start</template>
      <template v-else>Restart</template>
    </button>
  </div>
  <div id="timer">
    <div>
      {{ game.timeStr[0] }}:{{ game.timeStr[1] }}:{{ game.timeStr[2] }}
    </div>
    <div>
      {{ game.status }}
    </div>
  </div>
  <div id="area"
       @contextmenu.stop.prevent
       @pointerup="pointerUpEvt($event)"
       @pointerdown="pointerDownEvt($event)"
       @pointermove="pointerMoveEvt($event)"
  >
    <div v-for="(row,y) in area" :key="'y_'+y">
      <template v-for="(cell,x) in row" :key="'y_'+y+'_x_'+x">
        <!--        <template v-if="cell.open">
                  <div :data-x="x" :data-y="y" :class="{cell:true,cover:true,}"></div>
                </template>
                <template v-else-if="cell.flag">
                  <div :data-x="x" :data-y="y" :class="{
                  cell:true,cover:true,flag:true,discover:cell.discover,
                  correct:game.status!='gaming' && cell.flag && cell.mine,
                  wrong:game.status=='failed' && cell.flag && !cell.mine ,
                  }">⚐
                  </div>
                </template>
                <template v-else-if="cell.check">
                  <div :data-x="x" :data-y="y" :class="{
                  cell:true,cover:true,check:true,discover:cell.discover,
                  correct:game.status!='gaming' && cell.flag && cell.mine,
                  wrong:game.status=='failed' && cell.flag && !cell.mine ,
                  }">?
                  </div>
                </template>
                <template v-else>

                </template>-->
        <div
          :class="{
                  cell:true,
                  cover:!cell.open,
                  open:cell.open,

                  number:cell.open && cell.around,
                  flag:!cell.open && cell.flag,
                  check:!cell.open && cell.check,

                  discover:!cell.open && cell.discover,
                  correct:game.status!='gaming' && cell.flag && cell.mine,
                  wrong:(game.status=='failed' && cell.flag && !cell.mine) ,
                  explode:cell.explode,
                  }"
          :data-x="x"
          :data-y="y"
        >
          <template v-if="cell.open">
            {{ cell.mine ? '※' : '' }}
            {{ cell.around ? cell.around : '' }}
          </template>
          <template v-else>
            {{ cell.flag ? '⚐' : '' }}
            {{ cell.check ? '?' : '' }}
          </template>
        </div>
      </template>
    </div>
  </div>
  <div id="cssTestArea">
    <div>
      <span>coverd</span>
      <div class="cell cover"></div>
    </div>
    <div>
      <span>open</span>
      <div class="cell open"></div>
    </div>
    <div>
      <span>number</span>
      <div class="cell number number_1">1</div>
      <div class="cell number number_2">2</div>
      <div class="cell number number_3">3</div>
      <div class="cell number number_4">4</div>
      <div class="cell number number_5">5</div>
      <div class="cell number number_6">6</div>
      <div class="cell number number_7">7</div>
      <div class="cell number number_8">8</div>
    </div>
    <div>
      <span>discover</span>
      <div class="cell discover"></div>
    </div>
    <div>
      <span>fail</span>
      <div class="cell mine">※</div>
      <!--      <div class="cell mine wrong">※</div>-->
      <div class="cell mine explode">※</div>
      <!--      <div class="cell fail">⁜※⁂✕●◎◉◍◈◙〇▢</div>-->
    </div>
    <div>
      <span>flag</span>
      <div class="cell flag">⚐</div>
      <div class="cell check">?</div>
      <div class="cell flag wrong">⚐</div>
      <div class="cell flag correct">⚐</div>
      <!--      <div class="cell fail">⁜※⁂✕●◎◉◍◈◙〇▢</div>-->
    </div>
  </div>
</template>

<style lang="scss">
@use "sass:map" as map;
$fontSize: 20px;
$cellSize: 40px;
$colorDef: (
  background:hsl(0, 0%, 80%),
  text:hsl(0, 0%, 20%),
  button:hsl(0, 0%, 90%),
  buttonText:hsl(0, 0%, 20%),
  //
  mineBorderOpen:hsl(0, 0%, 60%),
  mineBorder:hsl(0, 0%, 20%),
  mineCover:hsl(0, 0%, 80%),
  mineHover:hsl(0, 0%, 60%),
  mineOpen:hsl(0, 0%, 70%),
  mineWrong:hsl(30deg, 60%, 70%),
  mineFail:hsl(0, 60%, 70%),
  mineSuccess:hsl(210deg, 60%, 70%),
);
body {
  //font-size: 0;
  background-color: map.get($colorDef, background);
  font-family: sans-serif;
  font-size: $fontSize;
  color: map.get($colorDef, text);
  > * {
    display: block;
    width: fit-content;
    margin: 0 auto;
  }
}
#menu {
  line-height: $fontSize*1.5;
  //display: flex;
  //justify-content: space-between;
  padding: 0 $fontSize;
  > * {
    margin: 0 $fontSize*0.5;
    display: inline-block;
  }
  label {
    padding: 0 $fontSize*0.5;
  }
  input {
    border-bottom: 1px solid;
    width: $fontSize*5;
    text-align: center;
  }
  button {
    background-color: map.get($colorDef, button);
    color: map.get($colorDef, buttonText);
    padding: 0 $fontSize*0.5;
    cursor: pointer;
  }
}
#timer {
  > * {
    display: inline-block;
    margin: 0 $fontSize*0.5;
  }
}
#area {
  margin: $fontSize auto;
  box-shadow: 0px 0px $cellSize*0.1 map.get($colorDef, mineBorder);
  touch-action: none;
  div {
    white-space: nowrap;
  }
}
#cssTestArea {
  > div {
    width: 400px;
    display: flex;
    justify-content: space-between;
  }
  span {
    margin-right: 20px;
  }
  .cell {
    //border: 1px solid black;
  }
}
.cell {
  display: inline-block;
  width: $cellSize;
  height: $cellSize;
  font-size: $cellSize*0.5;
  line-height: $cellSize;
  text-align: center;
  transition: 0.1s all;
  background-color: map.get($colorDef, mineCover);
  box-shadow: inset 0px 0px $cellSize*0.05 map.get($colorDef, mineBorder);
  //&.cover {
  //}
  &:hover {
    background-color: map.get($colorDef, mineHover);
  }
  &.open {
    background-color: map.get($colorDef, mineOpen);
    box-shadow: inset 0px 0px $cellSize*0.05 map.get($colorDef, mineBorderOpen);
  }
  &.number {}
  &.discover {
    background-color: map.get($colorDef, mineHover);
  }
  &.mine {
    //background-color: map.get($colorDef, mineFail);
  }
  &.wrong {
    background-color: map.get($colorDef, mineWrong);
  }
  &.explode {
    background-color: map.get($colorDef, mineFail);
  }
  &.correct {
    background-color: map.get($colorDef, mineSuccess);
  }
}
</style>
