Robust从0.4.0开始提供了一个基础的插桩平台，任何业务方如果想借助Robust的埋点（在基本所有的方法体体插入静态代理的代码），均可以通过实现Robust提供的相关接口，来完成自己独特的功能，比如说在每个方法的方法体前打印log等操作，具体使用如下：  

# 必备知识
Robust热更新系统会对Apk中所有方法（除了一些特殊方法外）都插入代码，类似于如下的效果:
原始方法体：

```java
	public long getIndex() {
	        return 100;
	    }
```
经过Robust插桩之后的方法体：

```java
public static ChangeQuickRedirect changeQuickRedirect;
    public long getIndex() {
         
            //PatchProxy中封装了获取当前className和methodName的逻辑，并在其内部最终调用了changeQuickRedirect的对应函数
            if(PatchProxy.isSupport(new Object[0], this, changeQuickRedirect, false)) {
                return ((Long)PatchProxy.accessDispatch(new Object[0], this, changeQuickRedirect, false)).longValue();
            }
         
        return 100L;
    }
```

在每个方法体最靠前的位置插入了一段静态代理，可以做到改变方法的逻辑。如果你们恰好也要类似的需求，就可以借助于Robust的插桩平台来做自己的事情。
# 实现的接口：

```java
public interface RobustExtension  {
    /**
     *
     * @return 关于接入方信息的描述，请保证各个业务方独立不同，且唯一不变。
     * 建议使用各个业务方包名+一些功能性描述，比如：com.meituan.robust android热更新系统
     */
    String describeSelfFunction();
 
    /**
     * 通知监听者信息，通知哪个监听者被执行了
     * @param msg，msg是describeSelfFunction中的返回内容
     */
    void notifyListner(String msg);
    /**
     * @param paramsArray 原方法的参数列表
     * @param current 当前对象的引用，即this对象，如果是static方法，值为null
     * @param methodNumber 方法的唯一编号
     * @param paramsTypeArray 方法参数类型列表
     * @param returnType 方法的返回值类型
     * 在方法的方法体最先执行的代码逻辑，请注意这个方法执行之后，原方法体中的其他逻辑不在执行
     * @return
     *
     */
    Object accessDispatch(RobustArguments robustArguments);
 
    /**
     *@param paramsArray 原方法的参数列表
     * @param current 当前对象的引用，即this对象，如果是static方法，值为null
     * @param methodNumber 方法的唯一编号
     * @param paramsTypeArray 方法参数类型列表
     * @param returnType 方法的返回值类型
     *
     * @return return true 代表不继续执行原有方法体，只执行accessDispatch方法的逻辑，并把accessDispatch的方法返回值作为原函数的返回值
     *          return false 代表执行其他的RobustExtension的实现或者原有方法体，但是可以在isSupport方法里面添加额外的逻辑，比如说记录当前的方法调用栈或者日志等
     */
    boolean isSupport(RobustArguments robustArguments);
 
}
```
例如我们实现一个在每个方法前打印log的功能：

```java

/**
 * Created by zhangmeng on 2017/5/9.
 */
 
public class LogExtension implements RobustExtension {
    @Override
    public String describeSelfFunction() {
        return "LogExtension Example";
    }
 
    @Override
    public void notifyListner(String msg) {
        //you can know here which RobustExtension execute by msg
    }
 
    @Override
    public Object accessDispatch(RobustArguments robustArguments) {
        return null;
    }
 
    @Override
    public boolean isSupport(RobustArguments robustArguments) {
        //因为我们只是在方法体前插入了一行log，没有必要替换原方法的逻辑，所以这个函数的返回值是false,
        //如果这个函数的返回值是true,那么原方法体的方法逻辑不在被执行，会执行accessDispatch方法逻辑。
        Log.d("LogExtension","arrived here class name is "+robustArguments.className+" method name "+robustArguments.methodName);
        return false;
    }
}
```
我们只是在方法体前面打印了Log，当然你还可以做很多事情，Robust热更新提供了一个窗口，可以在每个方法体内部逻辑执行前，执行一段其他的代码。
# 接口的注册
 
//在合适的位置注册到robust平台
PatchProxy.register(new LogExtension());
 
到此为止，你已经完成了对Robust平台插桩代码的接入，其中的重点在于LogExtension的实现。有问题欢迎反馈zhangmeng11#meituan.com
 
 
关于注册多个接口执行先后顺序的问题：
1、Robust热更新系统优先执行，也就是说只要打了补丁，优先保证补丁最先执行，其余注册的Extension将被忽略,并通知所有注册的监听者：patch execute ,other extension will be ignore   
2、如果没有补丁，那就按照注册的先后顺序，FIFO来执行Extension，但是事件只会被消费一次，如果有Extension A的isSupport返回的是ture，那么后续的Extension就不会被执行，只会通知其他Extension，A执行了。