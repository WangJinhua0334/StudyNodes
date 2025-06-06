# 一、组件基础















# 二、组件注册

## 2.1 组件命名

在注册组件的时候，我们始终需要给它起一个名字。组件命名需要遵循规范：

### 1.  kebab-case规范（短横线）

```
	Vue.component('my-component-name', { /* ... */ })
```

> 当使用 kebab-case (短横线分隔命名) 定义一个组件时，你也必须在引用这个自定义元素时使用 kebab-case，例如 `<my-component-name> </my-component-name>`。


### 2.  PascalCase规范（大驼峰）

```
	Vue.component('MyComponentName', { /* ... */ })
```

> 当使用 PascalCase (首字母大写命名) 定义一个组件时，你在引用这个自定义元素时两种命名法都可以使用。也就是说 `<my-component-name>` 和 `<MyComponentName>` 都是可接受的。

![[../../Pasted image 20250117212254.png]]

### 3. 组件的`name`属性

在组件定义时，通过组件的`name`属性指定组件的名称。

例如：
```
export default { 
	name: 'MyComponent', 
	// 其他选项... 
}
```

作用：
	- `递归组件`：如果你需要创建一个递归组件（即一个组件在其自身模板中使用自己），那么必须为该组件提供 `name` 属性。
	- `全局注册时的引用`：当通过 `Vue.component()` 方法全局注册组件时，如果没有显式地提供 `name`，Vue 会尝试从模块的默认导出对象中获取 `name` 属性作为组件的标识符。
	- `局部注册时的引用`：虽然局部注册不需要 `name`，但提供它仍然有助于提高代码的可读性和维护性。

### 4. 实践总结
 - 始终使用`PascalCase`完成组件命名，命名时使用 ES6 属性的速写，保持代码的简洁。
 - 在模板使用时，建议使用`PascalCase`方式，如果一定需要使用`kebab-case`的方式，建议给组件命名时加上前缀（通常为公司名称或者项目缩写），以避免和 html元素名称无冲突。无论使用哪一种方式，都要统一。
 - 在模板中使用组件时，无论是自闭合还是用结束标记结束，都应该保持统一。
 - `注意`：如果使用页面为模板开发，无法在模板中使用PascalCase


## 2.2 组件注册
一个 Vue 组件在使用前需要先被“注册”，这样 Vue 才能在渲染模板时找到其对应的实现。组件注册有两种方式：全局注册和局部注册。

### 1. 全局注册

我们可以使用 [Vue 应用实例](https://cn.vuejs.org/guide/essentials/application.html)的 `.component()` 方法，让组件在当前 Vue 应用中全局可用。

```
import { createApp } from 'vue'

const app = createApp({})

app.component(
  // 注册的名字
  'MyComponent',
  // 组件的实现
  {
    /* ... */
  }
)
```

如果使用单文件组件，你可以注册被导入的 `.vue` 文件：

```
import MyComponent from './App.vue'

app.component('MyComponent', MyComponent)
```

`.component()` 方法可以被链式调用：

```
app
  .component('ComponentA', ComponentA)
  .component('ComponentB', ComponentB)
  .component('ComponentC', ComponentC)
```

全局注册的组件可以在此应用的任意组件的模板中使用：

```
<!-- 这在当前应用的任意组件中都可用 -->
<ComponentA/>
<ComponentB/>
<ComponentC/>
```

所有的子组件也可以使用全局注册的组件，这意味着这三个组件也都可以在_彼此内部_使用。

### 2. 局部注册

全局注册虽然很方便，但有以下几个问题：

1. 全局注册，但并没有被使用的组件无法在生产打包时被自动移除 (也叫“tree-shaking”)。如果你全局注册了一个组件，即使它并没有被实际使用，它仍然会出现在打包后的 JS 文件中。
   
2. 全局注册在大型项目中使项目的依赖关系变得不那么明确。在父组件中使用子组件时，不太容易定位子组件的实现。和使用过多的全局变量一样，这可能会影响应用长期的可维护性。
   

相比之下，局部注册的组件需要在使用它的父组件中显式导入，并且只能在该父组件中使用。它的优点是使组件之间的依赖关系更加明确，并且对 tree-shaking 更加友好。

在使用 `<script setup>` 的单文件组件中，导入的组件可以直接在模板中使用，无需注册：

```
<script setup>
	import ComponentA from './ComponentA.vue'
</script>

<template>
  <ComponentA />
</template>
```

如果没有使用 `<script setup>`，则需要使用 `components` 选项来显式注册：

```
import ComponentA from './ComponentA.js'

export default {
  components: {
    ComponentA
  },
  setup() {
    // ...
  }
}
```

对于每个 `components` 对象里的属性，它们的 key 名就是注册的组件名，而值就是相应组件的实现。上面的例子中使用的是 ES2015 的缩写语法，等价于：

```
export default {
  components: {
    ComponentA: ComponentA
  }
  // ...
}
```

请注意：**局部注册的组件在后代组件中不可用**。在这个例子中，`ComponentA` 注册后仅在当前组件可用，而在任何的子组件或更深层的子组件中都不可用。

# 三、组件属性（组件选项）


## 3.1  Props选项

`props` 是组件中的一个选项，用于定义子组件期望从父组件接收的数据，并可以包含验证规则以确保传入的数据符合预期。它是一个`对象`或`数组`。

```
	



```




`prop` 是通过 `props` 定义的具体属性名称。它是父组件传递给子组件的单个数据项。

### 1. Prop的大小写 (camelCase vs kebab-case)

HTML 中的 attribute 名是大小写不敏感的，所以浏览器会把所有大写字符解释为小写字符。这意味着当你使用 DOM 中的模板时，camelCase (驼峰命名法) 的 prop 名需要使用其等价的 kebab-case (短横线分隔命名) 命名：

```
Vue.component(
	'blog-post', 
	{  
		// 在 JavaScript 中是 camelCase 的  
		props: ['postTitle'],  
		template: '<h3>{{ postTitle }}</h3>'  
	}
)
```

```
<!-- 在 HTML 中是 kebab-case 的 -->  
<blog-post post-title="hello!"></blog-post>
```

### 2. Props类型

`Props`既可以是数组类型，也可以是对象类型

```
props: ['name', 'age', 'sex']
```

如果你希望每个`Prop`都有指定的值类型，那么使用对象形式列出 `prop`。

- 在基于对象的语法中，每个`prop`可以进一步定义如下选项：
  
    - **`type`**：可以是下列原生构造函数之一：`String`、`Number`、`Boolean`、`Array`、`Object`、`Date`、`Function`、`Symbol`、任何自定义构造函数，或由上述内容组成的数组。在开发模式中，Vue 会检查一个 prop 的值是否匹配其声明的类型，如果不匹配则会抛出警告。
      
        还要注意，一个 `Boolean` 类型的 prop 会影响它在开发或生产模式下的值转换行为。详见 [Boolean 类型转换](https://cn.vuejs.org/guide/components/props.html#boolean-casting)。
        
    - **`default`**：为该 prop 指定一个当其没有被传入或值为 `undefined` 时的默认值。对象或数组的默认值必须从一个工厂函数返回。工厂函数也接收原始 prop 对象作为参数。
      
    - **`required`**：定义该 prop 是否必需传入。在非生产环境中，如果 required 值为[真值](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)且 prop 未被传入，一个控制台警告将会被抛出。
      
    - **`validator`**：将 prop 值作为唯一参数传入的自定义验证函数。在开发模式下，如果该函数返回`false`(即验证失败)，一个控制台警告将会被抛出。
    
> 难点：当 prop 类型是函数类型，父组件如何传递给子组件呢？

```
props: {
	name: {
		type: String,  // 数据类型
		default: '',   // 默认值
		required: true // 是否必传的值
	},
	age: {
		type: Number,  // 数据类型
		default: '',   // 默认值
		required: true // 是否必传的值
	},
	sex: {
		type: String,  // 数据类型
		default: '男',   // 默认值
		required: true // 是否必传的值
		validator: (value) => {
			return value == '男'｜｜ value == '女'
		}
	}
}
```

假如只对组件的Props中的prop类型进行限制，那么上述内容可以简写为：

```
props: {  
	name: String,
	age: Number,
	sex: String
}
```

### 3. 传递静态或动态 





## 3.2 ref选项

`ref` 属性用于为DOM元素或子组件注册一个引用信息，从而可以调用子组件的方法、访问其属性或者直接操作 DOM元素。

```
<!-- ParentComponent.vue --> 
<template> 
	<div> 
		<child-component ref="childComponent"></child-component> 
		<button @click="callChildMethod">调用子组件方法</button> 
	</div> 
</template> 
<script> 
	import ChildComponent from './ChildComponent.vue'; 
	export default { 
		components: { ChildComponent }, 
		methods: { 
			callChildMethod() { 
				// 使用 this.$refs 获取子组件实例并调用其方法 
				this.$refs.childComponent.someMethod(); 
			} 
		} 
	} 
</script>
```

```
<!-- ChildComponent.vue --> 
<template> 
	<div> 
		<!-- 子组件模板 --> 
	</div> 
</template> 
<script> 
	export default { 
		methods: { 
			someMethod() { 
				console.log('子组件的方法被调用了');
			} 
		} 
	} 
</script>
```


> 与`id`属性的区别：![[../../Pasted image 20250118193355.png]]


## 3.3 mixin 选项

mixins 是一种分发 Vue 组件复用功能的灵活方式。一个 mixin 对象可以包含任意数量的选项，如 data, computed, methods, components 等等，这些选项将被合并到使用该 mixin 的组件中。

以下是关于如何在 Vue 组件中使用 `mixins` 属性的一些关键点：

### 1. 定义 Mixin

你可以创建一个普通的 JavaScript 对象来定义一个 mixin：

```
const myMixin = {
  data() {
    return {
      mixinMessage: 'hello from mixin'
    }
  },
  created() {
    console.log('mixin hook called');
  },
  methods: {
    greet() {
      console.log('Hello, ' + this.mixinMessage);
    }
  }
};
```

### 2. 使用 Mixin

要在组件中使用这个 mixin，你只需要在组件的选项中添加 `mixins` 数组，并将你的 mixin 对象作为元素添加进去：

```
new Vue({
  el: '#app',
  mixins: [myMixin],
  created() {
    console.log('component hook called');
  },
  methods: {
    sayHello() {
      this.greet();
    }
  }
});
```

### 3. 合并策略

当组件和 mixin 中存在同名的选项时，Vue 会根据特定的规则进行合并：

- **数据对象 (`data`)**：如果组件和 mixin 都有 `data` 函数，它们的数据对象会被递归地合并在一起。
- **钩子函数**：对于生命周期钩子（如 `created`），来自 mixin 和组件的钩子将会被调用，且混合钩子会在组件钩子之前执行。
- **方法和计算属性**：如果有冲突的方法或计算属性名称，组件中的定义会覆盖 mixin 中的定义。

### 4. 全局混入

你也可以注册全局 mixin，这会影响每个之后创建的 Vue 实例。但请注意谨慎使用，因为它会影响到所有的组件，可能导致难以调试的问题。

```
Vue.mixin({
  // 全局混入选项
});
```



##  3.4 插件

Vue 插件是扩展 Vue.js 核心功能的一种方式，允许开发者添加全局级别的功能，而无需在每个组件中重复定义。插件可以用来添加全局方法或属性、注册全局资源（如指令、过滤器、过渡等）、通过 global API 添加组件选项，或者创建基于库的插件，例如路由管理（vue-router）、状态管理（vuex）等。

### 1. 定义插件

```
export default {
	install(Vue,x,y,z){
		console.log(x,y,z)
		//全局过滤器
		Vue.filter('mySlice',function(value){
			return value.slice(0,4)
		})

		//定义全局指令
		Vue.directive('fbind',{
			//指令与元素成功绑定时（一上来）
			bind(element,binding){
				element.value = binding.value
			},

			//指令所在元素被插入页面时
			inserted(element,binding){
				element.focus()
			},

			//指令所在的模板被重新解析时
			update(element,binding){
				element.value = binding.value
			}
		})

		//定义混入
		Vue.mixin({
			data() {
				return {
					x:100,
					y:200
				}
			},
		})

		//给Vue原型上添加一个方法（vm和vc就都能用了）
		Vue.prototype.hello = ()=>{alert('你好啊')}
	}
}
```

![[../../Pasted image 20250119084735.png|500]]
## 3.5 自定义事件

在 Vue.js 中，自定义事件是组件之间通信的重要方式之一。它们允许子组件向父组件发送消息或通知某些操作的发生。通过 `this.$emit` 方法，子组件可以触发一个自定义事件，并且可以选择性地传递额外的数据给监听该事件的父组件。


![[../vue3/Vue3组件/assets/Pasted image 20250120154027.png]]

> `实现步骤`： 
> 1.  子组件触发事件
> 2. 父组件监听事件

> 上述父组件监听方式有如下替换方式：（不建议：破坏了组件的封装性和独立性。）
![[../vue3/Vue3组件/assets/Pasted image 20250120165634.png]]



## 3.6 全局事件总线

在 Vue.js 中，事件总线（Event Bus）是一种用于实现组件间通信的模式，尤其适合处理非父子关系组件之间的通信。它通过创建一个空的 Vue 实例作为中央事件中心来工作，允许任何组件在这个实例上触发和监听事件。尽管 Vue 3 推荐使用组合式 API 和提供/注入等更现代的方法来进行跨组件通信，但在 Vue 2 中，事件总线仍然是一种常见的解决方案。

>原理图

![[../../Pasted image 20250121102134.png]]
> 如上图所示，例如B要给A传递信息，他们之间是兄弟节点，不能直接传递信息，要借助一个中介来传递，这时就假如有一个x可以充当它们的桥梁
> 如果B要给A传递信息，那么A可以给x绑定一个自定义事件，让x自身携带上这个事件，等别人触发的时候就会通过留在A中的事件回调接收到数据，这时B要给A传数据，就可以通过触发x身上的A给x绑定的自定义事件去给A传递数据

总结： 
1. **谁接收数据，谁就给x绑定事件，并且自身含有事件回调函数**
2. **谁发送数据，谁就触发事件**

### 1. 安装全局事件总线

```
//main.js
new Vue({
  ....
  beforeCreate(){
	 Vue.prototype.$bus = this    //安装全局事件总线，this就是当前应用的vm
  }
})
```

### 2. 使用全局事件总线

![[../../Pasted image 20250121131551.png]]


## 3.7 发布订阅模式实现组件间通信

`pubsub-js` 是一个轻量级的 JavaScript 库，它实现了发布-订阅（Publish-Subscribe，简称 Pub/Sub）模式。这种模式允许组件或模块之间解耦通信，使得系统更加灵活和易于维护。下面是对 `pubsub-js` 库的详细讲解，包括安装、基本用法、高级特性以及最佳实践。

###  1. 安装`pubsub-js`

使用 npm安装：
```
npm install pubsub-js --save
```

或者通过 CDN 引入： 直接在 HTML 文件中通过 `<script>` 标签引入 `pubsub-js`：

```
<script src="https://cdnjs.cloudflare.com/ajax/libs/pubsub-js/1.8.0/pubsub.min.js"></script>
```

### 2. 基本用法

>发布消息

使用 `PubSub.publish(topic, data)` 方法来发布一条消息。这会触发所有订阅了该主题的回调函数，并将数据传递给这些回调。

```
import PubSub from 'pubsub-js'; 
// 发布消息 
PubSub.publish('message-topic', 'Hello from Publisher!');
```


>订阅消息 (Subscriber)

使用 `PubSub.subscribe(topic, callback)` 方法来订阅特定的主题。当有新的消息发布到这个主题时，`callback` 函数就会被调用，并接收两个参数：消息名称 (`msg`) 和传递的数据 (`data`)。

```
import PubSub from 'pubsub-js'; 
export default { 
	created() { 
		// 订阅 'message-topic' 主题 
		this.token = PubSub.subscribe('message-topic', (msg, data) => { 
			console.log(`Received message: ${data}`); 
		}); 
	}, 
	beforeDestroy() { 
		// 取消订阅以避免内存泄漏 
		if (this.token) { PubSub.unsubscribe(this.token); } 
	} 
}
```


## 3.8 插槽

在子组件的模板`<template>...</template>`中定义多个插槽，父组件在使用子组件时，根据需要为插槽插入内容。

插槽使得父组件可以向子组件指定位置插入 HTML 结构，也是一种组件间通信方式，适用于`父组件--->子组件`

插槽分为：`默认插槽`、`具名插槽`、`作用域插槽`

#### 1. 默认插槽

> 默认插槽：没有指定名称的插槽，用于接收父组件传递的未明确指定插槽名称的内容。

> 用法
- 在子组件中使用`<slot></slot>`定义默认插槽的位置；
- 父组件在子组件间标签内填入内容；
- 在解析vue时，父组件在子组件标签中填入的内容会被渲染到子组件`<slot></slot>`位置处；

![](./assets/Pasted%20image%2020250203154721.png)

#### 2. 具名插槽

>**具名插槽**:  带有名称的插槽，用于接收父组件中明确指定插槽名称的内容

> 用法：
- 在子组件中使用`<slot name="插槽名称"></slot>`定义插槽并命名；
- 父组件中通过`<template v-slot:插槽名称> 插入的内容</template>`或简写为`<template #插槽名称>插入的内容</template>`来指定内容应该插入哪个具名插槽。






#### 3. 作用域插槽（难点）

> 作用域插槽：当父组件需要使用子组件中才有的数据时，将子组件中的数据绑定到插槽上，父组件在使用子组件标签时接收并使用传递的数据。

> 用法：
- 在子组件中，通过`<slot name="slotName" v-bind:数据名="数据值"></slot>`将数据传递给插槽；
- 在父组件中，通过`<template v-slot:slotName="slotProps"> 插入的内容</template>`接收数据，并使用`slotProps`来访问传递过来的数据。
	- `slotProps`以对象的形式接收子组件传递的数据;





#### 4. 动态插槽名

> 允许插槽的名称是动态的，根据组件的状态或其他条件来决定使用哪个插槽。

> 在父组件中，通过`:slot="动态名称"`来绑定插槽的名称，其中动态名称可以是一个计算属性、方法返回值或数据属性。




####  5. 插槽后备内容

> 当父组件没有为插槽提供内容时，子组件可以定义一些后备内容作为默认显示

> 在子组件的`<slot>`标签内部直接放置的内容，如果父组件没有为该插槽提供内容，则显示这些后备内容。



#### 6.  Vue 2.6.0之前与Vue 2.6.0后的比对






## 3.9 Vuex





# 四、过渡动画

Vue 提供了 `transition` 的封装组件，在下列情形中，可以给任何元素和组件添加进入/离开过渡

- 条件渲染 (使用 `v-if`)
- 条件展示 (使用 `v-show`)
- 动态组件
- 组件根节点

---

