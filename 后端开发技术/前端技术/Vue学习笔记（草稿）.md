# 插值表达式
插值表达式是一种`Vue`的模版语法，利用表达式进行插值，渲染到页面中。（表达式是可以被求值的代码，`js`引擎会将其计算出一个结果）
- 语法：`{{ 表达式 }}`
- 注意：
    ![[asset/image-20240413下午55440074.png]]
   

# Vue常用指令

指令（Directives）是 vue 为开发者提供的模板语法，用于辅助开发者渲染页面的基本结构。vue 中的指令按照不同的用途可以分为如下 6 大类：

① 内容渲染指令

② 属性绑定指令

③ 事件绑定指令

④ 双向绑定指令

⑤ 条件渲染指令

⑥ 列表渲染指令

## 内容渲染v-html与v-text

内容渲染指令用来辅助开发者渲染 DOM 元素的文本内容。常用的内容渲染指令有如下 3 个：`v-text`、`{{ }}`、`v-html`

- `v-html`
    
    - 设置元素的`innerHTML`
        
    - 语法：`v-html="表达式"` 。`<p v-html="intro">hello</p>`意思是将 intro 值渲染到 p 标签中
        
    - 使用该语法`会覆盖标签原有的内容`
        
- `v-text`
    
    - 设置元素的`innerText`
        
    - 语法：`v-text="表达式"`。`<p v-text="uname">hello</p>`意思是将 uame 值渲染到 p 标签中
        
    - 使用该语法会覆盖标签原有的内容
        
- `{{ }}`：专门用来解决 v-text 会覆盖默认文本内容的问题。这种 {{ }} 语法的专业名称是插值表达式
    

## 条件渲染v-show与v-if

条件渲染指令用来辅助开发者按需控制 DOM 的显示与隐藏。

- `v-show`：控制元素显示隐藏
    
    - 语法：`v-show="表达式"，表达式值true显示，false隐藏`
        
    - 原理：切换`display:none`控制显示隐藏
        
    - 场景：频繁切换显示隐藏的场景
        
- `v-if`：控制元素显示隐藏（条件渲染）
    
    - 语法：`v-if="表达式" 表达式值true显示，false隐藏`
        
    - 原理：基于条件判断，是否创建或移除元素节点
        
    - 场景：适用于不频繁切换的场景。
        
- `v-else`或`v-else-if`：辅助`v-if`进行判断渲染
    
    - 语法：`v-else` 、`v-else-if="表达式"`
        
    - 注意：需要紧挨着`v-if`一起使用

```vue
 <div id="app">
    <p v-if="gender==1">性别：♂ 男</p>
    <p v-else >性别：♀ 女</p>
    <hr>
    <p v-if="score >= 90">成绩评定A：奖励电脑一台</p>
    <p v-else-if="score >= 80">成绩评定B：奖励周末郊游</p>
    <p v-else-if="score >= 60">成绩评定C：奖励零食礼包</p>
    <p v-else-if="score < 60">成绩评定D：惩罚一周不能玩手机</p>
  </div>
  
  <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
  <script>

    const app = new Vue({
      el: '#app',
      data: {
        gender: 2,
        score: 95
      }
    })
  </script>
```

> `v-if`与`v-show`的区别：
> 
> - 实现原理不同：
>     
>     - v-if 指令会动态地创建或移除 DOM 元素，从而控制元素在页面上的显示与隐藏；
>         
>     - v-show 指令会动态为元素添加或移除 style="display: none;" 样式，从而控制元素的显示与隐藏；
>         
> - 性能消耗不同：
>     
>     - v-if 有更高的切换开销，而 v-show 有更高的初始渲染开销。因此：如果需要非常频繁地切换，则使用 v-show 较好；如果在运行时条件很少改变，则使用 v-if 较好
>         

## 事件绑定v-on

vue 提供了 v-on 事件绑定指令，用来辅助程序员为 DOM 元素绑定事件监听

- 作用：注册事件 = `添加监听` + `提供处理逻辑`
- 语法：
    - `v-on:事件名="内联语句"`。例如`<button v-on:click="count--">-</button>`
    - `v-on:事件名="methods中的函数名"`
    - `v-on:事件名="methods中的函数名(函数参数...)"`
    - `v-on:`可以简写为`@`，即`@事件名`
	```vue
<div id="app">
  <div class="box">
    <h3>小黑自动售货机</h3>
    <button @click="buy(5)">可乐5元</button>
    <button @click="buy(10)">咖啡10元</button>
    <button @click="buy(8)">牛奶8元</button>
  </div>
  <p>银行卡余额：{{ money }}元</p>
</div>

<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
  const app = new Vue({
    el: '#app',
    data: {
      money: 100
    },
    methods: {
      buy (price) {
        this.money -= price
      }
    }
  })
</script>
	```
    
- 事件修饰符
    - vue 提供了事件修饰符的概念，来辅助程序员更方便的对事件的触发进行控制。
    - 常用的 5 个事件修饰符如下：
     ```vue
<div id="app">
  <div class="box">
    <h3>小黑自动售货机</h3>
    <button @click="buy(5)">可乐5元</button>
    <button @click="buy(10)">咖啡10元</button>
    <button @click="buy(8)">牛奶8元</button>
  </div>
  <p>银行卡余额：{{ money }}元</p>
</div>

<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
  const app = new Vue({
    el: '#app',
    data: {
      money: 100
    },
    methods: {
      buy (price) {
        this.money -= price
      }
    }
  })
</script>
	```
## 属性绑定v-bind

- 动态设置html的标签属性
    
- 语法：`v-bind:属性名="表达式"`，可以简写成：`:属性名="表达式"`
    
    - `:class="对象/数组"`：动态设置`CSS`(操作`class`)
        
        - `:class="对象"`：对象中的键就是类名，值是布尔值。如果值为 true，有这个类，否则没有这个类。
            
        - `:class="数组"`：数组中所有的类，都会添加到盒子上，本质就是一个`class列表`。
            
    - `:style="样式对象"`：动态设置`CSS`(操作`style`)
        
        - 样式对象的键就是`css属性名`，值为`css属性值`。
            
```vue
<head>
  <title>Document</title>
  <style>
    .box {
      width: 200px;
      height: 200px;
      border: 3px solid #000;
      font-size: 30px;
      margin-top: 10px;
    }
    .pink {
      background-color: pink;
    }
    .big {
      width: 300px;
      height: 300px;
    }
  </style>
</head>
<body>

  <div id="app">
    <div class="box" :class="{ pink: true, big: true }">黑马程序员</div>
    <div class="box" :class="['pink', 'big']">黑马程序员</div>
  </div>
  <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
  <script>
    const app = new Vue({
      el: '#app',
      data: {

      }
    })
  </script>
</body>
```
 <head>  
   <title>Document</title>  
   <style>  
     .box {  
       width: 200px;  
       height: 200px;  
       border: 3px solid #000;  
       font-size: 30px;  
       margin-top: 10px;  
     }  
     .pink {  
       background-color: pink;  
     }  
     .big {  
       width: 300px;  
       height: 300px;  
     }  
   </style>  
 </head>  
```vue
<div id="app">
    <img :src="imgUrl" alt="">
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
  const app = new Vue({
    el: '#app',
    data: {
      imgUrl: './imgs/10-02.png',
      msg: 'hello 波仔'
    }
  })
</script>
```
## v-for
- 基于数据循环，多次渲染整个元素（数组、对象、数字…）
- 语法：
    - 遍历数组：`v-for="(item, index) in 数组"`，
        - `item`代表数组中的元素，
        - `index`代表`item`元素在数组中的下标
    - 遍历对象：`v-for="(value, key, index) in myobject"`
        - `key`代表对象的键，
        - `value`代表该键`value`的值，
        - `index`代表`key`是该对象的第几个属性。

## 双向绑定v-model

- 给表单元素使用，双向数据绑定，用来辅助开发者在不操作 DOM 的前提下，快速获取表单的数据。
    - 数据变化，视图自动更新
    - 视图变化，数据自动变化
![[asset/image-20240410下午73344810.png]]

![[asset/image-20240413下午62653566.png]]

- 语法：`v-model="变量"`
    ```vue
    <div id="app">
  账户：<input type="text" v-model="username"> <br><br>
  密码：<input type="password" v-model="password"> <br><br>
  <button @click="login">登录</button>
  <button @click="reset">重置</button>
</div>
<script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
<script>
  const app = new Vue({
    el: '#app',
    data: {
      username: '',
      password: ''
    },
    methods: {
      login () {
        console.log(this.username, this.password)
      },
      reset () {
        this.username = ''
        this.password = ''
      }
    }
  })
</script>
	```

> - 在`<input>`表单标签中
>     
>     - 对于输入框，`v-model`标签绑定的变量获取的是用户输入的内容
>         
>     ![[../../image-20240413下午52544130.png]]
>         
>     - 对于单选框、复选框、下拉框，`v-model`标签绑定的变量获取的是标签的`value值`。
>         ![[../../image-20240413下午52114013.png]]


