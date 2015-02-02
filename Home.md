spring 参考手册
spring 4.0.5发布版参考手册


作者
Rod Johnson , Juergen Hoeller , Keith Donald , Colin Sampaleanu , Rob Harrop , Thomas Risberg , Alef Arendsen , Darren Davison , Dmitriy Kopylenko , Mark Pollack , Thierry Templier , Erwin Vervaet , Portia Tung , Ben Hale , Adrian Colyer , John Lewis , Costin Leau , Mark Fisher , Sam Brannen , Ramnivas Laddad , Arjen Poutsma , Chris Beams , Tareq Abedrabbo , Andy Clement , Dave Syer , Oliver Gierke , Rossen Stoyanchev , Phillip Webb , Rob Winch , Brian Clozel , Stephane Nicoll , Sebastien Deleuze
4.0.5.RELEASE

Copyright © 2004-2014
Copies of this document may be made for your own use and for distribution to others, provided that you do not charge any fee for such copies and further provided that each copy contains this Copyright Notice, whether distributed in print or electronically.

spring 参考手册
spring 4.0.5发布版参考手册

## 4. IoC容器
### 4.1 springIOC容器和beans简介
本章包含spring的控制反转(IoC)的spring 框架实现 [1] 原理. IoC 又名 依赖注入 (DI). 它是一个有对象定义依赖的处理手法，也就是和和与其他对象协同工作, 可以通过以下途径定义依赖：构造参数、工厂方法的参数、在它构造实例后或者通过一个工厂方法返回实例后设置对象属性。容器创建bean时候， 注入 依赖。 这个过程倒转了, 因此得名控制反转 (IoC)。反转了哪些控制？不再是由bean自己控制依赖类的实例化和定位, 类似于 服务定位 模式的机制。

`org.springframework.beans` 和 `org.springframework.context` 这两个包是spring IOC容器的基础包. `BeanFactory` 接口 提供了各种配置，用于管理任何对象. `ApplicationContext` 是 `BeanFactory`的子接口. 它使集成Spring’s AOP功能 更容易; 消息资源处理(用于国际化),事件发布;应用层指定上下文环境，像用于web应用的`WebApplicationContext`.

简而言之, `BeanFactory` 提供了配置框架和基础功能, `ApplicationContext` 增加了更多的企业应用用能. `ApplicationContext` 是 `BeanFactory`的超集, 是本章的spring IOC示例中的指定容器. 用`BeanFactory` 替代 `ApplicationContext`, 更多的信息请参看 Section 4.17, “The BeanFactory”.

应用中的对象并且是由spring 容器 管理的，被称为beans.就是对象，由spring容器管理的诸如实例化、组装等等操作. , bean可以由应用中的多个对象组成。Bean通过容器和配置元数据 ，使用反射技术，去组装 依赖对象,