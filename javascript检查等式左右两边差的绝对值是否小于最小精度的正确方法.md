`Number.EPSILON`代表最小精度值，如果两个数的差值小于等于最小精度值那就这两个数就相等
```javascript
console.log( Math.abs(0.1 + 0.2 - 0.3) <= Number.EPSILON);
```