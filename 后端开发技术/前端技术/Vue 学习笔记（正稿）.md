
# 1.  Vue实例及其相关语法



# 2. Vue实例的相关属性

## 2.1 Vue实例

## 2.2 data 属性
`data`属性用于定义 `Vue` 实例的响应是状态，这意味着任何在`data`属性中定义的变量都是响应式的
>`响应式`——属性发生变化时，视图会自动更新以反应这些变化

## 2.3 methods 属性

`methods` 属性用于定义`可以在 Vue 实例或组件中调用的方法`。这些方法可以用来处理用户交互、执行业务逻辑、更改数据状态或者与其他部分的代码进行交互。



## 2.4 computed 属性（计算）

对于简单的计算，可以使用模板内的表达式来实现。
但是对于复杂运算，继续使用模版内的表达式就不太合适，这样会导致模板过重，难以维护。

这时就出现了计算属性。
![[../../Pasted image 20250107113735.png]]

## 2.5 watch属性（监听）
- 监听属性用于观察和响应数据的变化。具体来说，当 data 对象中的某个值发生变化时，你可以通过监听器来执行特定的逻辑。这在你需要执行异步操作或开销较大的操作时特别有用，因为这些操作不适合放在计算属性中。
- 每个监听器是一个`对象（键值对）`：
	- 键是你要监听的数据属性名；
	- 值是一个回调函数，当该属性变化时会调用这个回调函数；
	例如：
```
new Vue({ 
	el: '#app', 
	data: { 
		message: 'Hello Vue!'
	}, 
	watch: { 
		// 当 message 发生改变时，触发这个函数 
		message: function (newValue, oldValue) { 
			console.log('message changed from', oldValue, 'to', newValue); 
			}
		}
});
```


> `监听器` 
- 在默认情况下，仅在被监听的数据发生变化时触发。   
- 若希望监听器在组件创建后立即执行一次，可以使用 immediate 选项。例如：
```
watch: {
  message: {
    handler(newValue, oldValue) {
      console.log('message changed');
    },
    immediate: true
  }
}
```

- 对于对象或数组等复杂数据类型，默认情况下，Vue 只会在顶层属性变化时触发监听器。如果你需要监听对象内部的变化，可以设置 `deep` 选项为 `true` 来启用深度监听。
```
watch: {
  someObject: {
    handler() {
      console.log('someObject has changed');
    },
    deep: true
  }
}
```
> Vue实例自身的监听属性（`vm.$watch()`）可以监测对象内部值的改变，但Vue提供的watch默认不可以！


- 默认情况在，监听器直接响应数据变化，并立即执行。


