## Load scripts in two ways

```javascript
/**
 * #1 load hubot script from ./test/robot.js
 */
robot.loadFile(
    path.resolve(
        path.join("test")
    ),
    "robot.js"
);
```

```javascript
/**
 * #2 dynamic specify hubot script
 */
robot.respond(/hello/i, function(res){
    res.reply('world');
});
```

## Assert in two ways

```javascript
// #1 Add Testing Methods
// Add setFn method to replace adapter.reply and get msgObjs
adapter.forTesting(function(envelope, msgObjs){
    expect(msgObjs).match(expected);
    done();
});
```

```javascript
// #2 Using Sinon.JS
var stub = sinon.stub(adapter, '_sendReply');
robot.receive(msg, function() {
    sinon.assert.calledOnce(stub);
    sinon.assert.calledWith(stub, expected);
    stub.restore();
    done();
});
```
