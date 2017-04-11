<br>

## 트위너 성능 비교 (TweenMax, TweenLite, tween.js, Be) 

<br>

### 결론 
TweenMax == TweenLite > tween.js > be

성능과 사용성 모두 [TweenMax, TweenLite](https://greensock.com/tweenmax)가 좋습니다!

[tween.js](https://github.com/tweenjs/tween.js)는 사용성이 약간 떨어지나 성능은 나쁘지 않았습니다.

[Be](https://github.com/twipixel/be)는 다른 트위너에 비해 성능이 다소 떨어집니다.

<br>

### 테스트 방법
[PixiJS](http://www.pixijs.com)의 PIXI.Graphics 로 삼각형 3000개 생성하고 반복적으로 떨어지는 tween을 작성하였습니다.

tween.js에 초기값 설정(from) 기능이 없어 수동으로 설정하고 tween 합니다. 

대부분 3000개는 60fps를 유지합니다.

맨 하단 테스트 데모 실행 시 우측 상단에 breed 버튼으로 250개씩 tween을 추가하며 성능을 비교합니다.

<br>

### 테스트 코드
* TweenMax

  ```javascript
  this.graphics.x = Math.random() * 800;
  this.graphics.y = -30;
  TweenMax.to(this.graphics, 1, {delay: Math.random() * 10, x:Math.random() * 800, y:630, ease:Power1.easeOut, onComplete:this.tween, onCompleteScope:this});
  ```

* TweenLite

  ```javascript
  this.graphics.x = Math.random() * 800;
  this.graphics.y = -30;
  TweenLite.to(this.graphics, 1, {delay: Math.random() * 10, x:Math.random() * 800, y:630, ease:Power1.easeOut, onComplete:this.tween, onCompleteScope:this});
  ```

* tween.js

  ```javascript
  this.graphics.x = Math.random() * 800;
  this.graphics.y = -30;
  var tween = new TWEEN.Tween(this.graphics)
  .delay(Math.random() * 10 * 1000)
  .easing(TWEEN.Easing.Quadratic.Out)
  .to({ x:Math.random() * 800, y:630 }, 1000)
  .onComplete(this.tween.bind(this))
  .start();
  ```

* Be

  ```javascript
  this.graphics.x = Math.random() * 800;
  this.graphics.y = -30;
  var tween = Be.to(this.graphics, {x:Math.random() * 800, y:630}, 1, Quad.easeOut);
  tween.onComplete = this.tween.bind(this);
  var delay = Be.delay(tween, Math.random() * 10).play();
  ```

<br>

### 테스트 데모 보기

- [테스트 전체 페이지](https://rawgit.com/twipixel/es6-starterkit/master/dist/index.html)
- [TweenMax](https://rawgit.com/twipixel/es6-starterkit/master/dist/performance-tweenmax/index.html)
- [TweenLite](https://rawgit.com/twipixel/es6-starterkit/master/dist/performance-tweenlite/index.html)
- [tween.js](https://rawgit.com/twipixel/es6-starterkit/master/dist/performance-tweenjs/index.html)
- [Be](https://rawgit.com/twipixel/es6-starterkit/master/dist/performance-be/index.html)