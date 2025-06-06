
在 Web 应用中，用户的认证和鉴权是非常重要的一环。HTTP 是一个无状态的协议，一次请求结束后，下次在发送服务器就不知道这个请求是谁发来的了（同一个 IP 不代表同一个用户），这样就无法确定你的本次请求和上次请求是不是你发送的，那么此时可能就需要进行用户登录验证。对于用户来说，每次进入一个新页面时都需要用户登录，体验是十分差劲的。

==有没有相关方案解决此问题呢？（用户进行一次登录，后续进入新页面都不需要用户登录）==

==HTTP会话保持技术==应运而生，用来跟踪用户的整个会话。在web开发中，HTTP会话保持技术不断迭代，形成下述几种方案。

在讲解会话保持机制之前，我们需要储备有关的网络知识。

# 一、涉及的网络知识

## 1.1、 HTTP报文

用于HTTP协议交互的信息被称为`HTTP报文`。请求端(客户端)发送的HTTP报文叫`请求报文`，响应端发送的叫`响应报文`。HTTP报文本身是由多行（用CR+LF作换行符）数据构成的字符串文本。

`HTTP 报文`大致可分为`报文首部`和`报文主体`两块。两者由最初出现的空行（CR+LF）来划分。通常，并不一定要有报文主体。**请求报文**和**响应报文**的**报文结构不一样**，其中最大的区别就是在报文首部中，**各有各的特定的首部**。

- 报文首部：服务器或者客户端需要处理的请求或者响应的内容及其属性；
- 报文主体：被发送的数据。

![image-20240130152913017](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/8.%20%E5%AE%89%E5%85%A8%E6%8E%A7%E5%88%B6/assets/image-20240130152913017.png?lastModify=1714609193)

### 1.1.1、请求行与状态行
- **请求行**
    - 包含`用于请求的方法`、`请求URI`和`HTTP版本`。
- **状态行**
    - 包含`表明响应结果的状态码`、`原因短语`和`HTTP版本`。

### 1.1.2、 请求首部字段和响应首部字段

- 请求报文首部字段

| 字段名称                                            | 描述                                                                                                                                                                                        |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Accept`                                        | 客户端可接受的内容类型。例如，`text/html, application/json`。                                                                                                                                             |
| `Accept-Encoding`                               | 客户端能够理解的压缩算法。例如，`gzip, deflate`。                                                                                                                                                          |
| `Accept-Language`                               | 客户端可接受的语言。例如，`en-US,en;q=0.9`。                                                                                                                                                            |
| `Authorization`                                 | 用于身份验证的凭证，如基本身份验证、令牌等。例如，使用基本身份验证时，格式为`Basic base64(username:password)`。                                                                                                                  |
| `Cookie`                                        | 发送给服务器的`Cookie`                                                                                                                                                                           |
| `Host`                                          | 指定请求的域名或IP地址和端口号。例如，`www.example.com:80`。                                                                                                                                                 |
| `If-Match`、`If-Modified-Since`和 `If-None-Match` | 条件请求首部字段，用于在请求中包含条件谓词，以便更加智能地处理请求。例如，客户端可以使用`If-Modified-Since: Sat, 29 Oct 1994 00:00:00 GMT`来告诉服务器如果资源自该日期以来未被修改，则可以返回304 Not Modified状态码。                                              |
| `Origin`                                        | 主要用于CORS（跨源资源共享）策略中，它指定了发起请求的页面的源。例如，客户端可以发送`Origin: http://example.com`来表明请求来自[http://example.com网站。](http://example.xn--com-wj6ht4q./)                                                  |
| `Range`                                         | 用于请求某个资源的部分内容。例如，客户端可以发送`Range: bytes=0-99`来请求资源的第一个100个字节。                                                                                                                               |
| `Referer`                                       | 这个字段用来告诉服务器请求的来源页面URL。例如，当用户从一个页面点击链接跳转到另一个页面时，该字段通常包含跳转前的页面URL。                                                                                                                          |
| `User-Agent`                                    | 这个字段包含了关于发起请求的用户代理（通常是浏览器）的信息。这包括浏览器的类型、版本、操作系统及版本等信息。例如，User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36。 |

- 响应首部字段

| 首部字段               | 描 述                   |
| ------------------ | --------------------- |
| `Cache-Control`    | 控制缓存的行为               |
| `Connection`       | 表示是否需要持久连接            |
| `Content-Encoding` | 指定响应主体的编码方式           |
| `Content-Length`   | 指定响应主体的长度，以字节为单位      |
| `Content-Type`     | 指定响应主体的媒体类型           |
| `Date`             | 表示响应的创建时间             |
| `ETag`             | 提供与请求相关的实体的当前状态的标识符   |
| `Expires`          | 指定响应的过期时间             |
| `Last-Modified`    | 指定资源最后的修改时间           |
| `Location`         | 用于重定向，指定新的资源位置        |
| `Server`           | 表示响应的服务器信息            |
| `Set-Cookie`       | 设置`Cookie`，用于在客户端存储信息 |
| `WWW-Authenticate` | 用于指定用于访问资源的身份验证方法     |

> 服务端在HTTP响应头的`Set-Cookie`字段中保存`Cookie`，浏览器在接收该HTTP响应后，自动保存到浏览器的`Cookie`中
### 1.1.3 通用首部字段

|首部字段|描述|
|---|---|
|`Cache-Control`|控制缓存的行为，包括缓存的过期、重新验证等|
|`Connection`|控制连接的管理，例如 `Connection: keep-alive` 可以用于维持持久连接|
|`Date`|表示消息的创建时间|
|`Pragma`|用于向后兼容HTTP/1.0，一般不建议使用|
|`Trailer`|表示在消息尾部包含的首部字段的列表，只能用于分块传输编码的消息中|
|`Transfer-Encoding`|指定消息主体的传输编码方式，例如分块传输编码|
|`Upgrade`|用于升级协议，通常用于切换到更高版本的协议|
|`Via`|用于追踪消息经过的中间节点|
|`Warning`|用于提供关于消息状态或可能引起问题的其他信息|

### 1.1.4 实体首部字段

|首部字段|描述|
|---|---|
|`Allow`|用于响应中，指示对资源的有效的 HTTP 方法|
|`Content-Encoding`|指定对实体主体执行的内容编码，例如gzip、deflate等|
|`Content-Language`|指定实体主体的自然语言或语言组|
|`Content-Length`|指定实体主体的长度，以字节为单位|
|`Content-Location`|提供与实体主体相关的替代位置|
|`Content-MD5`|提供实体主体的 MD5 摘要，以防止实体在传输过程中被损坏|
|`Content-Range`|用于部分实体的范围请求，指定实体的字节范围|
|`Content-Type`|指定实体主体的媒体类型，例如text/html、application/json等|
|`Expires`|指定实体主体的过期时间|
|`Last-Modified`|指定实体主体的最后修改时间|

> 实体主体（Entity Body）是HTTP请求或响应中携带的数据部分（`报文主体`），它包含了实际的用户数据，比如HTML文档、JSON数据、图像文件等。在HTTP通信中，实体主体位于请求或响应的头部字段之后，即`报文主体`。

### 1.1.5 其他

除了上述字段之外，还有其他一些首部字段，具体取决于HTTP协议版本和实现。例如，HTTP/2引入了一些新的首部字段，如`authority`，用于指定请求的目标服务器。首部字段的使用可以根据需要动态演变。

> 在 HTTP/2 协议中，`authority` 信息实际上是通过伪首部 `:authority` 来传递的，而不是一个独立的常规首部字段。伪首部是一种特殊的首部，它在 HTTP/2 中用于表示一些元数据，例如请求的目标。
> 
> - **`:authority` 伪首部：** 在 HTTP/2 中，`:authority` 用于传递请求的目标，包括目标服务器的主机名和端口号。例如：
>     
>     ` :authority: www.example.com`：表示请求将被发送到 `www.example.com`。
>     
> - **在 HTTP/1.1 中的对应：** 在传统的 HTTP/1.1 协议中，这样的信息通常是通过 `Host` 首部字段传递的。上述 HTTP/2 中的示例等同于 HTTP/1.1 中的：`Host: www.example.com`
>     
> 所以，为了避免混淆，`:authority` 是 HTTP/2 中的伪首部，而在 HTTP/1.1 中，相应的信息通常通过 `Host` 首部字段传递。

## 1.2 浏览器本地存储

前端浏览器本地存储为Web开发者提供了几种在用户浏览器上持久化数据的机制，这有助于提升用户体验，比如存储用户设置、缓存数据等，而不必每次都从服务器获取。主要有以下几种方式：
1. **Cookie**
    - 最初设计用于维持用户会话状态，但现在也常用来存储少量数据。
    - 数据随着每个HTTP请求被发送到服务器，可能影响性能。
    - 一般限制在4KB左右，并且需要设置过期时间。
2. **Web Storage**
    - **localStorage**: 提供永久存储，除非用户主动清除或通过JavaScript删除，否则数据一直存在。
    - **sessionStorage**: 会话存储，仅在当前浏览器窗口或标签页存在，一旦关闭，数据就会被清除。
    - 两者都存储在客户端，不随HTTP请求发送，且存储空间比Cookie大，大多数现代浏览器支持至少5MB的存储空间，但实际可用空间取决于浏览器。
3. **IndexedDB**
    - 一种NoSQL数据库，适用于存储大量结构化数据，比如图片、文件或大量文本。
    - 支持事务处理，提供查询接口，更加灵活和强大。
    - 数据不会随HTTP请求发送，适合存储大量应用数据。
4. **Cache API (Service Worker Cache)**
    - 不是直接面向Web开发者的API，而是与Service Worker一起使用，用于离线存储资源，如HTML文件、CSS、JavaScript和图像等。
    - 使得Web应用能实现离线访问和更快的加载速度。
### 1.2.1 Cookie
`Cookie`是一种存储在用户计算机上的小文本文件，用于在客户端和服务器之间传递信息。`Cookie`主要用于跟踪用户的状态、存储会话信息、记录用户活动，以及实现其他与用户体验和网站功能相关的目标。

> 在以往看到的文章中会发现`Cookie`有两种含义：
> - 浏览器中存储信息的文件；（此处是这个意思）
> - 服务器端向浏览器发送的一段数据。
> 
> ==在此文中我会区分它：将浏览器中存储信息的`Cookie`称为`浏览器的Cookie`；将服务器端向浏览器发送的`Cookie`称为`HTTP Cookie`==。它们没有本质区别，都是在描述同一种技术。Cookie是HTTP协议的一部分，用来在客户端（浏览器）和服务器之间传递信息
> 
>- **HTTP Cookie**：这是正式的术语，指的是在HTTP协议的上下文中，服务器向客户端（通常是浏览器）发送一小段数据，并且客户端之后的每次请求都会将这段数据回传给服务器。这样做是为了让无状态的HTTP协议能够在多次请求之间维护状态信息，例如用户的登录状态、购物车内容或者用户偏好等。
>- **浏览器Cookie**：这是一个更通俗的说法，强调了Cookie是存储在用户浏览器上的。当提到浏览器Cookie时，我们同样指的是一段由服务器通过HTTP响应头设置、浏览器存储并随后在HTTP请求头中携带回服务器的小文本文件。它帮助网站记住用户的信息，提升用户体验。

特点：

- 服务器服务器通过HTTP响应头中的`Set-Cookie`字段发送`HTTP Cookie`给浏览器，浏览器会自动将其保存到`Cookie`中，以后每次请求同一域的服务器时，都自动在HTTP请求头中携带`HTTP Cookie`。
    
- 浏览器的Cookie存储的HTTP Cookie有过期时间限制（由服务器设置过期时间）：
    
    - **会话级别：** 如果未设置过期时间，Cookie将成为会话级别的Cookie，==仅在用户关闭浏览器之后有效==。
        
    - **持久性：** 设置过期时间将使`HTTP Cookie`成为持久性Cookie，根据设置的过期时间存储在用户计算机上，即使用户关闭浏览器，也会在指定时间内保持有效。
        

### 1.2.2 Web Storage(localStorage和sessionStorage)

Web Storage是一种在html5引入的浏览器端的客户端存储机制，它允许网页在用户本地存储键值对数据。Web Storage 提供了两种存储机制：`localStorage` 和 `sessionStorage`。

`localStorage` 和 `sessionStorage` 的区别如下：

1. **生命周期：**
    
    - **localStorage：** 数据存储在 `localStorage` 中是持久性的，即除非用户主动删除，否则数据会一直保存在用户的本地存储中。
        
    - **sessionStorage：** 数据存储在 `sessionStorage` 中是会话级别的，仅在用户关闭浏览器标签或窗口后被清除。在同一标签页或窗口的会话期间，数据一直有效。
        
2. **存储限制：**
    
    - **localStorage：** 通常每个域名下的 `localStorage` 存储空间限制为 5MB。该限制是基于域名的，不同的子域名（如`example.com`和`sub.example.com`）有不同的本地存储空间。
        
    - **sessionStorage：** 存储空间同样为 5MB，但仅在会话期间有效，因此数据通常较短暂。
        
3. **数据共享：**
    
    - **localStorage：** 存储在 `localStorage` 中的数据对于同一域名下的所有窗口和标签页都是共享的。即使是不同的页面，只要它们属于同一域名，就可以访问和共享相同的 `localStorage` 数据。
        
    - **sessionStorage：** 存储在 `sessionStorage` 中的数据仅对于同一窗口或标签页的会话期间有效。不同窗口或标签页之间的会话不共享 `sessionStorage` 数据。
        
4. **使用方式：**
    
    - **localStorage：**
		```java
		// 存储数据  
         localStorage.setItem("key", "value");  
         ​  
         // 获取数据  
         var value = localStorage.getItem("key");  
         ​  
         // 删除数据  
         localStorage.removeItem("key");  
         ​  
         // 清空所有数据  
         localStorage.clear();
		```
    - **sessionStorage：**
        ```java
         // 存储数据  
         sessionStorage.setItem("key", "value");  
         ​  
         // 获取数据  
         var value = sessionStorage.getItem("key");  
         ​  
         // 删除数据  
         sessionStorage.removeItem("key");  
         ​  
         // 清空所有数据  
         sessionStorage.clear();
		```
总体而言，选择使用 `localStorage` 还是 `sessionStorage` 取决于你希望数据在会话期间是否保持持久性，以及是否需要在不同窗口或标签页之间共享数据。
### 1.2.3 IndexedDB
`IndexedDB` 提供了一个类似 NoSQL 的 `key/value` 数据库，它可以存储大量结构化数据，甚至是文件和 blob。 每个域至少有 1GB 的可用空间，并且最多可以达到剩余磁盘空间的 60%。

`IndexedDB` 于 2011 年首次实现，并于 2015 年 1 月成为 W3C 标准，它具有良好的浏览器支持：

![img](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/8.%20%E5%AE%89%E5%85%A8%E6%8E%A7%E5%88%B6/assets/v2-0f1603e4df0e9de22467edde3b25275b_r-6620522.jpg?lastModify=1714609193)

> 本人不会前端，没有使用过IndexedDB，故不展开讲解

## 1.3 会话保持过程中信息传递的方式

> 此节中的的`Cookie`、`Session ID`、`token`可能不理解，各位看官可以先跳过，了解登录凭证是如何传递方式即可。

- `服务器`—>`浏览器`：①HTTP响应头的`Set-Cookie`字段；②通过HTTP响应体
    
    - 通过HTTP响应头的`Set-Cookie`字段传递`用户登录信息`、`Session ID`，浏览器收到响应后自动将`用户登录信息`、`Session ID`存储到浏览器的`Cookie`中。
        
    - 通过HTTP响应体传递`token`。
        
- `浏览器`—> `服务器`：①通过HTTP请求头的`Cookie`、`Authorization`字段；②通过HTTP请求的URL
    - 通过HTTP请求头的`Cookie`字段传递`浏览器Cookie中的信息`或`Session ID`；
    - 通过HTTP请求头的`Authorization`字段传递`token`；
    - 在HTTP请求的URL中以请求参数的形式存放`token`；
        

> 看完本节后，有各位老爷肯定会疑问：
> 
> - 为什么`token`、`Session ID`可以存放在HTTP响应体、HTTP请求的URL中，`HTTP Cookie`、不能呢？
>     
>     - `token`都是对用户凭证信息进行加密生成的，而`HTTP Cookie`、`Session ID`没有经过加密，放在HTTP响应体中容易暴露给中间代理或者缓存系统。
>         
> - `token`为什么不能放在HTTP请求头的`Set-Cookie`字段？
>     
>     - `token`放在HTTP请求头的`Set-Cookie`字段，前端自动存到`Cookie`中，受同源限制。

## 1.4 同源策略和跨域访问（未完成）

### 1.4.1 同源策略

- **同源**
    
    - 两个URL地址具有==相同的协议、主机名和端口号==。
        
        ![image-20240131121729773](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/8.%20%E5%AE%89%E5%85%A8%E6%8E%A7%E5%88%B6/assets/image-20240131121729773.png?lastModify=1714609193)
        
- **同源策略**
    
    - 同源策略（Same-Origin Policy）是一种安全机制，用于Web浏览器中防止不同源的网页脚本访问彼此的敏感数据。目的是限制来自不同源的脚本对共享的资源的访问，以防止潜在的安全漏洞。
        
    > 通俗的理解：浏览器规定，A 网站的 JavaScript，不允许和非同源的网站 C 之间，进行资源的交互，
    > 
    > 例如：
    > 
    > - 无法读取非同源网页的 Cookie、LocalStorage 和 IndexedDB
    >     
    > - 无法接触非同源网页的 DOM
    >     
    > - 无法向非同源地址发送 Ajax 请求
    >     
    

### 1.4.2 跨域访问

跨域访问（Cross-Origin Access）指的是在 Web 安全模型下，一个网页的脚本试图请求另一个网页上的资源时，这两个网页的域（协议、域名、端口号）不一致。同源策略（Same-Origin Policy）限制了这种跨域请求，以保护用户的安全和隐私。

同源策略规定了以下情况下的跨域访问：

1. **协议不同：** 例如，从 `http://example.com` 请求 `https://example.com`。
    
2. **域名不同：** 例如，从 `http://example.com` 请求 `http://api.example.com`。
    
3. **端口号不同：** 例如，从 `http://example.com` 请求 `http://example.com:8080`。
    

跨域访问受到同源策略的限制，但有一些技术手段可以用于允许跨域访问：

1. **CORS（跨域资源共享）：** 服务器端可以通过设置响应头中的 `Access-Control-Allow-Origin` 等相关字段，来明确指定哪些域是被允许访问资源的。CORS 是一种灵活而安全的跨域解决方案，被广泛应用于现代Web开发中。
    
2. **JSONP（JSON with Padding）：** 通过动态创建 `<script>` 标签，网页可以利用 `<script>` 元素对其他域上的JSON数据进行请求。JSONP 是一种较为老旧的跨域技术，但仍然在一些场景下使用。
    
3. **代理服务器：** 在同源策略下，前端页面可以通过向自己的域发起请求，然后由自己的服务器再转发请求到目标域，最后再将响应返回给前端页面。这样的代理服务器可以绕过同源策略的限制。

跨域访问需要谨慎处理，因为在不合适的情况下可能导致安全风险。开发者应该了解并使用适当的跨域解决方案，确保在维护用户安全和隐私的同时实现需要的数据交互。

# 二、基于 Session 和 Cookie的会话管理机制

在 Web 应用发展的初期，大部分采用基于 `Session` 和 `Cookie` 的会话管理方式。

## 2.1 概念讲解（Cookie和Session）

`Cookie` 和 `Session` 都是在Web开发中用于维护用户状态和实现会话管理的重要概念。

### 2.1.1 **Cookie（浏览器中的 Cookie）**

- **定义：**
    
    - `Cookie` 是在用户计算机上存储的==小型文本文件==，准确讲，是浏览器这个应用进程的文本文件（简称：==浏览器中的`Cookie`==），其中的信息==由服务器生成==并通过 HTTP 响应头的 `Set-Cookie` 字段发送到客户端。
        
    - `Cookie`可以被用户禁止，所以在使用时，必须确保在在浏览器Cookie被禁止时浏览器仍然能保存`Session ID`(使用浏览器本地缓存Web Storage或Indexed DB)
        
- **作用：**
    
    - 以==键值对==的形式存储用户的信息，比如用户的一些偏好设置、跟踪用户的活动，以及在浏览器和服务器之间会话的状态。
        
- **信息传递方式：**
    
    - 服务器–>浏览器：服务器生成`Cookie`信息并通过==HTTP响应头==的 `Set-Cookie` 字段传递信息
        
    - 浏览器–>服务器：通过==HTTP请求头==的`Cookie`字段传递信息
        
- **过期时间：**
    
    - `Cookie`可以设置过期时间，可以是会话级别（在浏览器关闭时过期）或持久性的（在设定的时间后过期）。过期时间由服务器在发送Cookie时设置。
        
- **域和路径：**
    
    - Cookie可以与特定的域名和路径关联。这样，浏览器只会在符合条件的请求中发送相应的Cookie。
        
- **安全标志：**
    
    - 可以通过设置`Secure`标志来指示这个Cookie只能在HTTPS连接中发送，增加了传输的安全性。另外，通过设置`HttpOnly`标志，可以防止通过JavaScript访问Cookie，提高安全性。
        

> HTTP响应头中的`Set-Cookie`字段值是一个字符串，包含一个或多个键值对以及一些可选的属性。以下是 `Set-Cookie` 字段的基本格式和一些常见的属性：
> 
>  httpCopy code  
>  Set-Cookie: key=value; [expires=date;] [domain=domain;] [path=path;] [secure;] [HttpOnly;] [SameSite=Strict|Lax|None;]
> 
> - **key=value**：键值对表示要设置的 Cookie 的名称和值。
>     
> - **expires=date**：可选属性，指定 Cookie 的过期日期和时间，以 GMT 格式表示。过了这个时间点后，浏览器将不再发送该 Cookie 到服务器。
>     
>     - `expires` 属性的值是一个 GMT 格式的日期字符串。具体语法如下：
>         
>          httpCopy code  
>          Set-Cookie: name=value; expires=Sat, 26 Jan 2024 12:00:00 GMT;
>         
>         在这个示例中，`expires` 属性将 `name` 为 `value` 的 Cookie 的过期时间设置为 2024 年 1 月 26 日 12:00:00 GMT。一旦过了这个时间点，浏览器就会停止发送该 Cookie。
>         
>     - 一些注意事项和常见用法：
>         
>         1. **GMT 格式**：`expires` 属性的值必须是一个 GMT 格式的日期字符串。这确保了在不同时区之间的一致性。
>             
>         2. **过期时间点**：设置的过期时间应该是一个未来的时间点。如果过期时间设置为当前时间或过去时间，浏览器将立即删除该 Cookie。
>             
>         3. **过期时间影响**：过期时间的设置可以影响浏览器行为。当 Cookie 过期后，浏览器通常会自动删除该 Cookie，不再发送到服务器。这有助于确保客户端和服务器之间的状态信息得到及时更新。
>             
> - **domain=domain**：可选属性，指定 Cookie 有效的域名。默认是发出请求的域名。
>     
> - **path=path**：可选属性，定义了服务器上能够访问到该 Cookie 的路径。这样的设置允许在同一域名下的不同路径中使用不同的 Cookie。
>     
>     - 语法如下：
>         
>          httpCopy code  
>          Set-Cookie: name=value; path=/example;
>         
>         在这个示例中，`path=/example` 表示该 `Cookie` 仅在路径为 `/example` 及其子路径下的资源被请求时才会被发送到服务器。如果用户在其他路径下发起请求，浏览器则不会发送该 `Cookie`。
>         
>     - 一些注意事项和常见用法：
>         
>         1. **默认值**：如果不设置 `path` 属性，Cookie 将默认为可在设置它的页面所在路径及其子路径下使用。
>             
>         2. **路径匹配规则**：`path` 属性的匹配是前缀匹配。例如，如果设置了 `path=/example`，那么以 `/example` 开头的所有路径都会匹配，如 `/example`, `/example/page1`，但不包括 `/anotherexample`。
>             
>         3. **路径层次结构**：设置 `path` 属性可以帮助组织和管理 Cookie，使其仅在特定的路径下生效，从而提高对不同路径的资源的控制。
>             
> - **secure**：可选属性，指示浏览器仅在通过 HTTPS 协议发送请求时才发送 Cookie。
>     
> - **HttpOnly**：可选属性，指示浏览器不允许通过 JavaScript 访问 Cookie，有助于防止 XSS 攻击。
>     
>     - `HTTP Cookie` 设置了 `HttpOnly` 属性后，尽管前端无法通过 JavaScript 直接访问 `HttpOnly` Cookie，但在正常的浏览器行为下，浏览器会自动将该 Cookie 发送到服务器，仍然可以实现有效的会话保持。这样有效保护了用户的敏感信息，防止恶意脚本通过 XSS 攻击获取到 Cookie 内容。这对于提高 Web 应用程序的安全性是非常重要的。
>         
> - **SameSite=Strict|Lax|None**：可选属性，用于指定在跨站点请求中是否发送 Cookie。这个属性有三个值：`Strict`、`Lax` 和 `None`。
>     
>     1. **Strict**：
>         
>         - `SameSite=Strict` 表示严格的同源策略。在这种情况下，浏览器仅在当前网页的 URL 与请求目标完全相同时才会发送 Cookie。如果请求是跨站点的，浏览器将不会发送 Cookie。
>             
>         - 这有助于防止 CSRF 攻击，但可能导致某些网站的功能不正常，尤其是当网站的子域之间需要共享 Cookie 时。
>             
>     2. **Lax**：
>         
>         - `SameSite=Lax` 是较为宽松的同源策略。在 Lax 模式下，浏览器只会在顶级导航时发送 Cookie。例如，当用户通过链接点击进入网站时，浏览器会发送 Cookie，但在嵌套的页面请求中不会发送。
>             
>         - 这也有助于防止一些 CSRF 攻击，同时仍允许一些符合用户预期的跨站点请求。
>             
>     3. **None**：
>         
>         - `SameSite=None` 表示没有同源策略限制，即始终发送 Cookie，即使是跨站点的请求。
>             
>         - 当需要支持跨域的单点登录等场景时，可能需要将 Cookie 设置为 `SameSite=None`，但在这种情况下，还需要配合 `Secure` 标志，确保只在加密的连接上发送 Cookie，以增强安全性。
>             
>     
>     示例：
>     
>      Set-Cookie: mycookie=value; SameSite=Strict;  
>      Set-Cookie: mycookie=value; SameSite=Lax;  
>      Set-Cookie: mycookie=value; SameSite=None; Secure;
>     
>     在选择 `SameSite` 的值时，需要根据具体应用场景和安全要求进行权衡。较严格的同源策略提供更高的安全性，但可能导致一些功能受到限制。在设置 `SameSite=None` 时，务必搭配 `Secure` 标志，以确保 Cookie 只在安全的连接上发送。
>     
> 
> 一些注意事项：
> 
> - **属性之间用分号分隔**：每个属性之间用分号分隔，最后一个属性之后不需要分号。
>     
> - **键值对和属性的顺序不固定**：属性的顺序不影响 Cookie 的设置，但键值对的顺序可能影响浏览器的行为。
>     
> 
> 示例：
> 
>  httpCopy code  
>  Set-Cookie: username=johndoe; expires=Sun, 26 Jan 2025 12:00:00 GMT; domain=.example.com; path=/; secure; HttpOnly; SameSite=Strict;
> 
> 在实际应用中，根据需要设置这些属性，以满足安全性、隐私性和应用需求。

### 2.1.2 **Session（会话）**

Session（会话）是一种在Web开发中用于维护用户状态的机制，通过在==服务器端==存储用户数据来跟踪用户的会话信息。服务器中存储的Session信息通常包括以下内容：

1. **Session ID：** 一个唯一的标识符，用于标识特定用户的会话。该ID通常是在用户首次访问网站时生成，并在用户的每个后续请求中传递回服务器。
    
2. **用户数据：** 关联特定用户的相关数据，比如用户的身份验证状态、用户的个性化设置、购物车内容等。这些数据在用户会话期间被存储和更新。
    
3. **过期时间：** 为了控制服务器上的存储空间和确保安全性，Session通常会设置一个过期时间。一旦用户在一段时间内没有活动，服务器就可能清理掉过期的Session。
    

总体而言，`Session`是一种重要的机制，用于在无状态的HTTP协议下维护用户的状态信息，从而提供更个性化、一致性和安全的用户体验。

## 2.2 工作原理

当用户第一次通过浏览器使用用户名和密码访问服务器时，服务器会验证用户数据，验证成功后在服务器端写入`session`数据，向客户端浏览器返回`Session ID`，浏览器将`Session ID`保存在`cookie`中，当用户再次访问服务器时，浏览器会携带`Session ID`，服务器会拿着`Session ID`从数据库获取`session`数据，然后进行用户信息查询，查询到，就会将查询到的用户信息返回，从而实现状态保持。

> 1. 浏览器使用用户名密码进行认证
>     
> 2. 服务端生成并存储 Session，将 SessionID 通过 Cookie 返回给浏览器
>     
> 3. 浏览器访问需要认证的接口时在 Cookie 中携带 SessionID
>     
> 4. 服务端通过 SessionID 查找 Session 并进行鉴权，返回给客户端浏览器需要的数据
>     

服务器浏览器服务器浏览器在登录页面输入用户名和密码校验用户名和密码，生成并存储Session用户访问页面获取HTTP请求头中的Cookie字段值(Session ID)后，校验身份HTTP 请求头的Cookie字段携带用户名和密码等登录信息Session ID作为HTTP响应头中的Set-Cookie字段值传递给浏览器Session ID作为HTTP请求头中的Cookie字段值传递给服务器端返回浏览器需要的数据Cookie与Session流程图

默认情况下，`当我们关闭浏览器的时候，cookie会被删除`。但可以通过修改cookie 的expire time使cookie在一定时间内有效； Java程序中session都有一个默认的过期时间，其中tomcat中的默认时间为30分钟，根据需要我们可以去手动设置session的过期时间。

## 2.3 基于 Session 方式的机制的弊端

> 服务端需要存储 Session，并且由于 Session 需要经常快速查找，通常存储在内存或内存数据库中，同时在线用户较多时需要占用大量的服务器资源。
> 
> 当需要扩展时，创建 Session 的服务器可能不是验证 Session 的服务器，所以还需要将所有 Session 单独存储并共享。
> 
> 由于客户端使用 Cookie 存储 SessionID，在Cookie跨域场景下需要进行兼容性处理，同时这种方式也难以防范 CSRF 攻击。
> 
> Session保持会话依赖于Cookie,而移动端App没有Cookie，这种机制不通用

`1、服务器压力增大`

通常session是存储在内存中的，每个用户通过认证之后都会将session数据保存在服务器的内存中，而当用户量增大时，服务器的压力增大。

`2、扩展性不强，Session共享麻烦`

如果将来搭建了多个服务器，虽然每个服务器都执行的是同样的业务逻辑，但是session数据是保存在内存中的（不是共享的），用户第一次访问的是服务器1，当用户再次请求时可能访问的是另外一台服务器2，服务器2获取不到session信息，就判定用户没有登陆。

`3、CSRF跨站伪造请求攻击`

session是基于cookie进行用户识别的, cookie如果被截获，用户就会很容易受到跨站请求伪造的攻击。

`4、Cookie的不可跨域名性`

Cookie具有不可跨域名性。根据Cookie规范，浏览器访问Google只会携带Google的Cookie，而不会携带Baidu的Cookie。浏览器判断一个网站是否能操作另一个网站Cookie的依据是域名。

`5、不适应于移动端App`

Session保持会话依赖于Cookie,而移动端App没有Cookie，这种机制不通用。

## 2.4 Session的存储

### 2.4.1 单机环境

在单机环境中，Session可以直接保存在服务器中

### 2.4.2 集群环境

集群环境中需要解决两个问题：

- ==`Session`共享问题==
    
    - 定义：在集群环境中，不能保证==属于同一个会话的多个请求都被同一台服务器接收==，那么很有可能导致会话中断，让用户重新登录。
        
    - 为了解决Session共享问题，有两种方案：
        
        - ==Session复制==：将不同服务器上 `session` 数据进行复制，用户登录，修改，注销时，将 `session` 信息同时也复制到其他机器上面去。
            
            ![图片](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/8.%20%E5%AE%89%E5%85%A8%E6%8E%A7%E5%88%B6/assets/640-6422368.png?lastModify=1714609193)
            
            > 这种实现的问题就是实现成本高，维护难度大，并且会存在延迟登问题。
            
        - ==Session集中存储==：将`session` 单独放在一个服务中进行存储，所有的服务器需要校验`session`时统一来这个服务中去取。这样就避免了同步和维护多套 `session` 的问题。一般我们都是使用 redis 进行集中式存储 `session`。
            
            ![image-20240128150741566](file:///Users/wangzhiwei/Library/Mobile%20Documents/com~apple~CloudDocs/Documents/Typora/Java%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/2.%20Spring%E5%85%A8%E5%AE%B6%E6%A1%B6%E5%AD%A6%E4%B9%A0/SpringBoot%E7%B3%BB%E5%88%97/8.%20%E5%AE%89%E5%85%A8%E6%8E%A7%E5%88%B6/assets/image-20240128150741566.png?lastModify=1714609193)
            
            > SPringBoot项目可以使用`Spring Session`来解决`Session`共享问题。
            
        - `nginx`配置`ip_hash`。让相同 IP 的请求在负载均衡时都打到同一台机器上
            
- ==`Cookie`同源问题==
    
    - 定义：集群环境下，服务器通过HTTP 响应头中的`Set-Cookie`字段把`Session ID`传递给客户端，假如`Session ID`存储在浏览器的`Cookie`中，只有在请求同一域下的资源时，请求才会把`Session ID`带上
        
    - 解决办法：跨域处理
        

# 三、基于 Token 的会话管理机制

鉴于基于 `Session` 的会话管理方式存在上述多个缺点，基于 `Token` 的==无状态==会话管理方式诞生了。

> 所谓==无状态==，就是服务端不再存储用户登录信息，甚至是不再存储 Session。

## 3.1 Token讲解

- `定义`：在HTTP会话机制中，`token` 通常指的是身份验证令牌（`Authentication Token`）或访问令牌（`Access Token`），本质上是字符串，里面包含了用户信息，过期时间，加密方式等。
    
- `作用`：唯一标识用户的会话，用于在客户端和服务器之间进行==身份`验证`和`授权`==，以保持用户的身份状态和实现安全的资源访问。
    
- `token`中最常见的是`JWT（Json Web Token）`
    
    > `JWT`由三部分组成：`Header（头部）`、`Payload (负载)`、`Signature（签名)`；头部和负载以JSON形式存在，三部分的内容都分别单独经历过Base64URL编码，以`.`拼接成一个JWT。
    > ```java
    > eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NDQ1MTE3NDMsImp0aSI6IjYxYmVmNjkyLTE4M2ItNGYxYy1hZjE1LWUwMDM0MTczNzkxOSJ9.CZzB2-JI1oPRFxNMaoFz9-9cKGTYVXkOC2INMoEYNNA
    > ```
    > 
    > - `Header`存储了所使用的加密算法和 Token 类型。
    >     
    > ```java
    >   {
	>	  "alg": "HS256",
	>	  "typ": "JWT"
	>   }
    > ```
    > 
    > 
    > - Payload 是负载，JWT 规范规定了一些字段，并推荐使用，开发者也可以自己指定字段和内容，例如下面的内容。
    > ```java
    > 	{
	>	  username: 'yage',
	>	  email: 'sa@simpleapples.com',
	>	  role: 'user',
	>	  exp: 1544602234
	>	}
    > ```
    > 
    > 
    > > 即使JWT有签名加密机制，但是 payload 内容都是明文记录，除非记录的是加密数据。
    > 
    > - Signature 部分用来验证 JWT Token 是否被篡改，所以这部分会使用一个 Secret 将前两部分加密，逻辑如下：
    >     
    >     `HMACSHA256(base64UrlEncode(header) + "." + base64UrlEncode(payload), secret)`
    >     
    

## 3.2 工作原理

基于`Token`的会话机制的流程如下：

1. 客户端发送HTTP请求，通过HTTP请求（请求头的Cookie、POST请求的请求体）传递用户信息（用户名、密码等等）；
    
2. 服务器获取HTTP请求携带的用户信息并对其进行校验，校验通过后生成 `token` ，通过HTTP响应头的`Set-Cookie`字段或者响应体传递给前端；
    
3. 客户端将 `Token`保存到浏览器本地缓存中，等到下一次发送请求时通过HTTP请求（①请求头的`Authorization`字段，②以URL中的请求参数形式）传递给服务器端；
    
4. 服务端通过解码 Token 进行校验并鉴权，返回响应的数据给前端；
    
![[asset/Token会话机制工作原理.png]]

服务器浏览器服务器浏览器用户在登录页面输入登录信息用户访问新页面发送POST请求，请求体携带用户登录信息校验用户名和密码，生成 token（服务器不存储token）通过HTTP响应体传递token使用js代码将token存储到浏览器本地存储中将token放在URL参数或者HTTP请求头的Authorication字段中，传给服务端将token解码，进行登录校验并鉴权返回浏览器需要的数据基于Token的会话保持机制的工作流程

## 3.3 Token机制相对于Session和Cookie机制的好处

- `支持跨域访问`：Cookie是不允许跨域访问的，这一点对Token机制是不存在的，前提是传输的用户认证信息通过HTTP头传输。
    
- `无状态`(也称：服务端可扩展行)：Token机制在服务端不需要存储session信息，因为Token 自身包含了所有登录用户的信息，只需要在客户端的cookie或本地介质存储状态信息.
    
- `更适用CDN`：可以通过内容分发网络请求你服务端的所有资料（如：javascript，HTML,图片等），而你的服务端只要提供API即可.
    
- `去耦`：不需要绑定到一个特定的身份验证方案。Token可以在任何地方生成，只要在你的API被调用的时候，你可以进行Token生成调用即可.
    
- `更适用于移动应用`：当你的客户端是一个原生平台（iOS, Android，Windows 8等）时，Cookie是不被支持的（你需要通过Cookie容器进行处理），这时采用Token认证机制就会简单得多。
    
- `CSRF`：`因为不再依赖于Cookie`，所以你就不需要考虑对CSRF（跨站请求伪造）的防范。
    
- `性能`：一次网络往返时间（通过数据库查询session信息）总比做一次HMACSHA256计算 的Token验证和解析要费时得多.
    
- `不需要为登录页面做特殊处理`：如果你使用Protractor 做功能测试的时候，不再需要为登录页面做特殊处理.
    
- `基于标准化`：你的API可以采用标准化的 JSON Web Token (JWT). 这个标准已经存在多个后端库（.NET, Ruby, Java,Python, PHP）和多家公司的支持（如：Firebase,Google, Microsoft）.
    

# 四、单点登录

`单点登录`（Single Sign-On，简称SSO）是一种身份验证和访问控制的机制，允许用户在访问多个相关但独立的软件系统或应用程序时只需登录一次，而无需为每个系统单独提供身份验证凭据。

## 4.1 工作原理
- ==当客户端为App时==

![[asset/image-20240201155521815.png]]
> - 用户进入 A 系统，没有登录凭证（ticket），A 系统给他跳到 SSO
> - SSO 没登录过，也就没有 sso 系统下没有凭证（注意这个和前面 A ticket 是两回事），输入账号密码登录
> - SSO 账号密码验证成功，通过接口返回做两件事：一是种下 sso 系统下凭证（记录用户在 SSO 登录状态）；二是下发一个 ticket
>- 客户端拿到 ticket，保存起来，带着请求系统 A 接口  
>- 系统 A 校验 ticket，成功后正常处理业务请求
>- 此时用户第一次进入系统 B，没有登录凭证（ticket），B 系统给他跳到 SSO  
>- SSO 登录过，系统下有凭证，不用再次登录，只需要下发 ticket
>- 客户端拿到 ticket，保存起来，带着请求系统 B 接口

- ==当客户端为浏览器时，由于浏览器本地缓存都是有跨域限制的，所以需要调整上述流程==
![[asset/image-20240201192057797.png]]

图中我们通过颜色把浏览器当前所处的域名标记出来。注意图中灰底文字说明部分的变化。

- 在 SSO 域下，SSO 不是通过接口把 ticket 直接返回，而是通过一个带 code 的 URL 重定向到系统 A 的接口上，这个接口通常在 A 向 SSO 注册时约定
    
- 浏览器被重定向到 A 域下，带着 code 访问了 A 的 callback 接口，callback 接口通过 code 换取 ticket
    
- 这个 code 不同于 ticket，code 是一次性的，暴露在 URL 中，只为了传一下换 ticket，换完就失效
    
- callback 接口拿到 ticket 后，在自己的域下 set cookie 成功
    
- 在后续请求中，只需要把 cookie 中的 ticket 解析出来，去 SSO 验证就好
    
- 访问 B 系统也是一样