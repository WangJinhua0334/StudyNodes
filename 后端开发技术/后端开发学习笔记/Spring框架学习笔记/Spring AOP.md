AOP又名Aspect Oriented Programming 意为 ‘面向切面编程’。通过`预编译`和`运行期间动态代理`来实现程序功能的统一维护的一种技术。AOP思想是OOP(面向对象)的延续 在 OOP 中, 我们以类(class)作为我们的基本单元, 而 AOP中的基本单元是 Aspect(切面)，AOP是软件行业的热点，也是Spring框架中的一个重要内容，是函数式编程的一种延伸范式。

# 一、AOP相关概念

- `连接点(Join Point)`----插入额外逻辑的位置
- `切入点(PointCut)` ---- 匹配一组连接点的表达式。通常使用正则表达式或者更复杂的语言来定义哪些方法应该被应用通知。

- `通知（Advice）`：在切点处执行的动作。有几种类型的通知：
  - `前置通知（Before）`：在连接点之前运行。
  - `后置通知（After returning）`：在连接点正常完成后运行。
  - `异常通知（After throwing）`：在连接点因抛出异常而退出时执行。
  - `最终通知（After）`：无论连接点是正常完成还是异常退出都会执行。
  - `环绕通知（Around）`：包围一个连接点，能够选择是否继续执行该连接点，并可以在其前后进行自定义行为。

# 二、注解

`SpringBoot`项目中有关`Spring Aop`的注解：

- **@Aspect**：用于标注一个类为切面。这个注解通常与其他通知注解一起使用来定义具体的横切逻辑。
- **@Pointcut**：用于定义切入点表达式，即指定哪些方法需要被拦截。它通常位于一个无返回值的方法上，并且该方法体通常是空的，其名称就是切入点的标识符。
- **@Before**：前置通知注解，表示在目标方法执行之前执行的通知。可以用来实现如权限检查、日志记录等功能。
- **@After**（或更具体地使用 @AfterReturning 和 @AfterThrowing）：
  - **@AfterReturning**：后置通知，在方法成功执行之后执行。适用于对方法输出进行处理或记录的情况。
  - **@AfterThrowing**：异常通知，在方法抛出异常之后执行。可以用来捕获异常并做相应的处理。
  - **@After**：最终通知，无论方法是否抛出异常都会执行。类似于try-catch语句中的finally块。
- **@Around**：环绕通知，是最强大的一种通知类型，可以控制何时以及是否执行目标方法。它接收一个`ProceedingJoinPoint`类型的参数，通过调用proceed()方法来继续执行被拦截的方法。
- **@EnableAspectJAutoProxy**：这是一个配置类级别的注解，用于开启Spring AOP的支持。一般添加在配置类上以确保AOP代理能够正常工作。



# 三、相关类

## 3.1 JoinPoint类

`JoinPoint` 是 Spring AOP（面向切面编程）中的一个核心接口，它代表了程序执行过程中的某个特定点（连接点）。在 AOP 中，连接点可以是方法调用、方法执行、异常抛出等事件。Spring AOP 主要支持 **方法执行** 类型的连接点。

`JoinPoint` 接口提供了对当前连接点上下文的访问能力，例如方法签名、目标对象、代理对象、参数等信息。它是所有通知（Advice）的基础，无论是前置通知、后置通知还是环绕通知，都可以通过 `JoinPoint` 获取到相关的上下文信息。（但是不能获取方法上的注解）

`JoinPoint` 的主要作用是提供当前 AOP 切入点的上下文信息，方便开发者在通知中获取和操作这些信息。例如：

- 获取被拦截的方法名。
- 获取方法的参数。
- 获取目标对象或代理对象。
- 打印日志时记录上下文信息。

内部方法有：

```java
Signature getSignature()   // 获取当前连接点的签名信息，包含类名、方法名和参数类型等

object getTarget()         // 返回目标对象实例（即被代理的对象）

Object getThis()           // 返回代理对象实例（即动态生成的代理对象）

Object getArgs()           // 获取传递给目标方法的实际参数列表

SourceLocation getSourceLocation()    // 获取源代码位置

StaticPart getStaticPart()            // 获取静态部分信息（如方法签名等不会随每次调用而改变的信息）

String toShortString()                // 返回一个简短的描述字符串，通常用于日志输出等场景
  
String toLongString()                 // 返回一个详细的描述字符串，包含更多的上下文信息
```



`ProceedingJoinPoint` 是 Spring AOP 中的一个接口，主要用于环绕通知 (`@Around` advice)。它继承自 `JoinPoint` 接口，并在此基础上增加了 `proceed()` 方法，允许你在环绕通知中控制目标方法的执行。以下是 `ProceedingJoinPoint` 和其父接口 `JoinPoint` 提供的主要方法：

`JoinPoint` 提供的方法（`ProceedingJoinPoint` 继承）

- **`String toShortString()`**
   返回一个简短的描述字符串，通常用于日志输出等场景。
- **`String toLongString()`**
   返回一个详细的描述字符串，包含更多的上下文信息。
- **`String toString()`**
   返回一个表示此连接点的字符串，通常是该方法的签名。
- **`Object getThis()`**
   获取代理对象实例。
- **`Object getTarget()`**
   获取目标对象实例。
- **`Object[] getArgs()`**
   获取传递给目标方法的实际参数列表。
- **`Signature getSignature()`**
   获取目标方法的签名信息，包括`类名`、`方法名`和`参数类型`等。
- **`SourceLocation getSourceLocation()`**
   获取源代码位置信息（文件名和行号）。注意：这在某些环境中可能不可用。
- **`StaticPart getStaticPart()`**
   获取静态部分的信息，比如方法签名等不会随每次调用而改变的信息。

`ProceedingJoinPoint` 提供的方法

- **`Object proceed() throws Throwable`**
   继续执行被拦截的目标方法。可以不带参数调用，也可以带一个 `Object[]` 参数来替换原始参数值。
- **`Object proceed(Object[] args) throws Throwable`**
   使用提供的参数继续执行被拦截的目标方法。

## 3.2 Signature类及其实现类

### 3.2.1 Signature类

`Signature` 是一个接口，定义了获取连接点基本信息的方法。它是所有签名类型的基类，提供了对目标方法或构造函数的基本信息访问。主要方法：

- `String getDeclaringTypeName()`：返回包含此签名的类的全限定名。（全限定名—类的完整名称，包含包的路径和类名）
- `String getName()`：返回签名的名称（例如方法名或构造函数名）。
- `String toShortString()`、`toLongString()`、`toString()`：提供不同详细程度的字符串表示形式。



### 3.2.2 MethodSignature

专门用于描述方法签名，提供了与方法相关的详细信息，例如方法名、参数类型、返回类型等。常用方法有：

- `Method getMethod()`：获取反射的 `Method` 对象。
- `Class<?>[] getParameterTypes()`：获取方法参数类型的数组。
- `Class<?> getReturnType()`：获取方法的返回类型。
- `boolean isVarArgs()`：判断方法是否接受可变数量的参数。

### 3.2.3 ConstructorSignature

专门用于描述构造函数签名，提供了与构造函数相关的详细信息，例如构造函数的参数类型。常用方法有：

- `Constructor<?> getConstructor()`：获取反射的 `Constructor` 对象。
- `Class<?>[] getParameterTypes()`：获取构造函数参数类型的数组。

### 3.2.4 FieldSignature

专门用于描述字段签名，提供了与字段相关的信息，例如字段名和字段类型。常用方法有：

- `String getName()`：获取字段名。
- `Class<?> getFieldClass()`：获取字段的类型。

使用场景：

- 当切面拦截的是字段访问或修改操作时，Spring 会提供 `FieldSignature` 实例。
- 注意：Spring AOP 默认不支持字段级别的拦截，需要结合其他工具（如 AspectJ）才能实现字段级别的操作。

























# 入门案例

### 1. 添加依赖

首先确保你的`pom.xml`文件中有`spring-boot-starter-aop`的依赖：

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### 2. 创建主应用程序类

创建一个标准的Spring Boot应用程序启动类，并启用AOP支持：

```
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.EnableAspectJAutoProxy;

@SpringBootApplication
@EnableAspectJAutoProxy // 开启AOP支持
public class AopDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(AopDemoApplication.class, args);
    }
}
```

### 3. 创建业务逻辑类

接下来，创建一个简单的服务类，我们将在其方法上应用AOP切面：

```
import org.springframework.stereotype.Service;

@Service
public class MyService {

    public void performTask() {
        System.out.println("Executing the task.");
    }
}
```

### 4. 创建切面类

现在，创建一个切面类，使用注解定义前置通知、后置通知和环绕通知：

```
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {


	/**
	* 该方法没有方法体，作用是给切入点表达式起一个名字，方便在其他地方引用。
	* 在后续的通知（Advice）中，可以通过 `performTaskOperation()` 来引用这个切入点表达式。
	*/
    @Pointcut("execution(* com.example.aopdemo.service.MyService.performTask(..))")
    public void performTaskOperation() {}

    @Before("performTaskOperation()")
    public void logBefore() {
        System.out.println("LoggingAspect: Log before method execution");
    }

    @After("performTaskOperation()")
    public void logAfter() {
        System.out.println("LoggingAspect: Log after method execution");
    }

    // 环绕通知示例
    /*
    @Around("performTaskOperation()")
    public void logAround(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("LoggingAspect: Log around before method execution");
        try {
            joinPoint.proceed(); // 执行目标方法
        } finally {
            System.out.println("LoggingAspect: Log around after method execution");
        }
    }
    */
}
```

在这个例子中，我们通过`@Pointcut`定义了一个切入点表达式，它匹配了`MyService`类中的`performTask()`方法。然后，我们分别使用`@Before`和`@After`注解添加了前置和后置通知。注释掉的部分展示了如何实现环绕通知。

> 1. 为什么要定义一个切入点方法：
> - 切入点表达式通常是一个复杂的字符串，直接在通知中使用时，可能会显得冗长且难以理解。通过定义一个切入点方法并赋予它有意义的名字，可以让代码更直观。



### 5. 测试

你可以编写一个简单的测试类或直接在控制器中调用`MyService`的方法来查看效果：

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class TestController {

    @Autowired
    private MyService myService;

    @GetMapping("/test")
    public String test() {
        myService.performTask();
        return "Check your console output.";
    }
}
```

访问`/test`路径，你会在控制台看到类似如下的输出：

```
LoggingAspect: Log before method execution
Executing the task.
LoggingAspect: Log after method execution
```

这表明我们的AOP切面成功地在方法执行前后添加了日志记录。

