# 命令的创建与注册

一个命令应该是mz.mzlib.minecraft.command.Command的实例

它的基本设置方法都会返回自身，因此我们可以用链式构造它，但下面的教程中我们会分步创建

## 创建Command实例

直接调用构造器，第一个参数是命令的名称，后面的参数是它的别名（可选）

```java
Command command = new Command("demo", "d");
```

## 设置命名空间

命令可以以两种名称调用以防重名，/name 和 /namespace:name

其中name是你的命令名，namespace是命令的命名空间，默认是minecraft，一般设置成你的插件名(MOD_ID)

```java
command.setNamespace("demo");
```

## 设置命令处理器

你当然需要规定如何处理你的命令，使用setHandler

```java
command.setHandler(context->
{
    if(!context.successful)
        return;
    if(!context.doExecute)
        return;
    // do sth. on execute
    context.sender.sendMessage(Text.literal("Hello World!"));
});
```

其中context是一个CommandContext的实例

我们先判断context.successful，它代表命令是否被成功解析

然后我们判断context.successful，它表示命令是否应该被执行（否则只是需要补全命令）

最后是我们命令执行的代码，示例中我们发送一条Hello World给命令发送者

## 注册命令

一般地，我们在一个模块中注册这个命令，不需要手动注销

```java
public class Demo extends MzModule
{
    public static Demo instance = new Demo();
    
    public Command commandDemo=new Command("demo", "d");
    
    @Override
    public void onLoad()
    {
        // ...
        this.register(this.commandDemo);
    }
}
```

## 添加子命令

awa

## 设置命令权限检查器

awa

## 处理命令参数

awa