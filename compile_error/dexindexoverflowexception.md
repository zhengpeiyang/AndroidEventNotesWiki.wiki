# DexIndexOverflowException
    同时在工程中引入了多个第三方jar包，导致调用的方法数超过了android设定的65536个（DEX 64K problem），进而导致dex无法生成，也就无法生成APK文件。
### 解决办法
#####    1. 在项目的build.gradle文件的dependencies 节中添加分包设置2. 

```
dependencies { 
		... 
   		compile 'com.android.support:multidex:' 
   		... 
	}
```
#####    2. 通过在defaultConfig节中设置multiDexEnabled标签为true，开启multi-dexing支持.

```
defaultConfig { 
   	... 
	multiDexEnabled true 
	... 
}
```
#####    3. 处理Application
1. 如果没有创建自己的Application,直接在AndroidManifest.xml文件的Application声明中添加：android:name="android.support.multidex.MultiDexApplication"
2. 如果创建了自己的Application，设置自己的Application类继承：android.support.multidex.MultiDexApplication
3. 如果因特殊情况继承了其他类，不能多继承，可以重写 attachBaseContext() 方法

```
public class MyApplication extends FooApplication { 
   @Override 
   protected void attachBaseContext(Context base) { 
      super.attachBaseContext(base); 
      MultiDex.install(this); 
   } 
}
```
#####    5, 编译过程中有可能内存溢出，
```
dexOptions { 
   incremental true 
   javaMaxHeapSize "4g" 
}
```

#####    引用来源
* <http://www.cnblogs.com/yeahgis/p/4660873.html>
* <http://stackoverflow.com/questions/27377080/after-update-of-as-to-1-0-getting-method-id-not-in-0-0xffff-65536-error-i>
* <http://developer.android.com/tools/building/multidex.html>

> 感谢所有人的付出，愿开源世界更美好