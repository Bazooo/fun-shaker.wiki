# Shaker.add()

> Adds a new object to the shaker

### `shaker.add(callback [, interval, name])`

```javascript
shaker.add(my_callback, 3000, 'my_callback_name');
```

### `shaker.add(shakerObject)`

```javascript
shaker.add({
  callback: my_callback,
  interval: 3000,
  name: 'my_callback_name'
});
```

## Arguments

| Name | Description |
| ---- | ----------- |
| callback | Function with no argument to be called back on shake |
| interval | *(Optional)* Interval between calls on autoshake |
| name | *(Optional)* Unique name for the shaker object |