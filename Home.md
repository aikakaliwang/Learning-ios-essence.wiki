Welcome to the Learning-ios-essence wiki!
一、内存管理

Objective-C提供了三种内存管理方式：manual retain-release（MRR，手动管理），automatic reference counting（ARC，自动引用计数），garbage collection（垃圾回收）。iOS不支持垃圾回收；ARC作为苹果新提供的技术，苹果推荐开发者使用ARC技术来管理内存；这篇笔记主要讲的是手动管理。

内存管理的目的是：
1.不要释放或者覆盖还在使用的内存，这会引起程序崩溃；
2.释放不再使用的内存，防止内存泄露。iOS程序的内存资源是宝贵的。

MRR手动管理内存也是基于引用计数的，只是需要开发者发消息给某块内存（或者说是对象）来改变这块内存的引用计数以实现内存管理（ARC技术则是编译器代替开发者完成相应的工作）。一块内存如果计数是零，也就是没有使用者（owner），那么objective-C的运行环境会自动回收这块内存。

objective-C的内存管理遵守下面这个简单的策略：
注：文档中把引用计数加1的操作称为“拥有”（own，或者take ownership of）某块对象/内存；把引用计数减1的操作称为放弃（relinquish）这块对象/内存。拥有对象时，你可以放心地读写或者返回对象；当对象被所有人放弃时，objective-C的运行环境会回收这个对象。
1.你拥有你创建的对象
也就是说创建的对象（使用alloc，new，copy或者mutalbeCopy等方法）的初始引用计数是1。
2.给对象发送retain消息后，你拥有了这个对象
3.当你不需要使用该对象时，发送release或者autorelease消息放弃这个对象
4.不要对你不拥有的对象发送“放弃”的消息


注：简单的赋值不会拥有某个对象。比如：
...
NSString *name = person.fullName;
...
上面这个赋值操作不会拥有这个对象（这仅仅是个指针赋值操作）；这和C++语言里的某些基于引用计数的类的行为是有区别的。想拥有一个objective-C对象，必须发送“创建”或者retain消息给该对象。


dealloc方法
dealloc方法用来释放这个对象所占的内存(包括成员变量)和其它资源。
不要使用dealloc方法来管理稀缺资源，比如文件，网络链接等。因为由于bug或者程序意外退出，dealloc方法不能保证一定会被调用。


Accessor Methods和内存管理
Accessor Methods，也就是对象的property（属性）的getter和setter方法。显然，如果getter返回的对象已经被运行环境回收了，那么这个getter的返回值是毫无意义的。这就需要在setter方法里“拥有”相应的property。
比如：
@interface Counter : NSObject
@property (nonatomic, retain) NSNumber *count;
@end
getter方法仅仅返回成员变量就可以：
-(NSNumber *)count {
    return _count;
}
setter方法需要保证对这个成员变量的“拥有”：
-(void)setCount:(NSNumber *)newCount {
    [newCount retain];          //拥有新值
    [_count release];             //放弃老值
    _count = newCount;       //简单赋值
}

使用Accessor Methods
以下是一种使用方式：
...
NSNumber *zero = ［NSNumber alloc] initWithInteger:0];
[self setCount:zero];
[zero release];
...
以下是一种可能引发错误的，偷懒的使用方式：
...
NSNumber *zero = ［NSNumber alloc] initWithInteger:0];
[_count release];
_count = zero;  //这个代码做了不合理的假设－_count对象“拥有”了某个内存。当修饰count属性的
                         //attribute发声变化时，这个假设就不一定正确了。
...

不要在初始化方法（Initializer）和dealloc方法里使用Accessor Methods
不要在初始化方法里使用accessor methods的原因可能是（原文档中没有说明）：在初始化方法里，成员变量处于最初的状态，并没有任何值。考虑到一个成员变量的setter方法一般会对成员变量的旧值发送release消息。这种行为在初始化方法里没有意义。
如果需要在Initializer里给成员变量赋值，可参见一开始提到的原始文档里给出的示例代码。


使用weak reference（弱引用）来避免retain cycle
对一个对象发送retain消息会创建对这个对象的强引用（strong reference）。如果两个对象都有一个强引用指向对方，那么就形成了一个环（retain cycle）。这个环使得这两个对象都不可能被release。
弱引用（weak reference）指的是一种non-owning（非拥有）的关系，比如简单指针赋值关系。使用弱引用避免了retain cycle。但是需要注意的是，弱引用不能保证弱引用指向的对象是否存在，所以发消息给这个对象时一定要小心。如果弱引用指向的对象已经释放，那么发送消息给它会导致程序崩溃。所以，需要一点点额外的操作来使用弱引用所指的对象。比如，当向notification center注册一个对象时，notification center保存了一个指向这个对象的弱引用。当这个对象被回收时，需要通知下notification center。


当你使用对象时，要确保这个对象不会被回收。主要要注意以下两种情形：
1.当一个对象从collection对象（collection指的数组之类的集合）移除时，如果这个仅被collection对象拥有，那么移除操作了会被即可回收。所以如果要使用这个将要移除的对象，要先retain。
2.当“父”对象回收时。这和情形1类似。


Autorelease Pool
Autorelease Pool可以延后发送release消息给一个对象。发送一个autorelease消息给一个对象，相当于说这个对象在“一定时期”内都有效，“一定时期”后再release这个对象。
Autorelease Pool几个要点：
－autorelease pool是一个NSAutoreleasePool对象。
－程序里的所有autorelease pool是以桟（stack）的形式组织的。新创建的pool位于桟的最顶端。当发送autorelease消息给一个对象时，这个对象被加到栈顶的那个pool中。发送drain给一个pool时，这个pool里所有对象都会受到release消息，而且如果这个pool不是位于栈顶，那么位于这个pool“上端”的所有pool也会受到drain消息。
－一个对象被加到一个pool很多次，只要多次发送autorelease消息给这个对象就可以；同时，当这个pool被回收时，这个对象也会收到同样多次release消息。简单地可以认为接收autorelease消息等同于：接收一个retain消息，同时加入到一个pool里；这个pool用来存放这些暂缓回收的对象；一旦这个pool被回收（drain），那么pool里面的对象会收到同样次数的release消息。
－UIKit框架已经帮你自动创建一个autorelease pool。大部分时候，你可以直接使用这个pool，不必自己创建；所以你给一个对象发送autorelease消息，那么这个对象会加到这个UIKit自动创建的pool里。某些时候，可能需要创建一个pool：
1.没有使用UIKit框架或者其它内含autorelease pool的框架，那么要使用pool，就要自己创建。
2.如果一个循环体要创建大量的临时变量，那么创建自己的pool可以减少程序占用的内存峰值。（如果使用UIKit的pool，那么这些临时变量可能一直在这个pool里，只要这个pool受到drain消息；完全不使用autorelease pool应该也是可以的，可能只是要发一些release消息给这些临时变量，所以使用autorelease pool还是方便一些）
3.创建线程时必须创建这个线程自己的autorelease pool。
－使用alloc和init消息来创建pool，发送drain消息则表示这个pool不再使用。pool的创建和drain要在同一上下文中，比如循环体内

os的对象继承于NSObject,   该对象有一个方法:retainCount (内存引用计数) ；当成员变量什么的在声明时期retaincount值为0，我们要使内存没什么泄露也就是要让其retaincount值为0。
 *如果最后引用计数大于0  则会内存泄露 leak  *如果引用计数等于0还对该对象进行操作，则会出现内存访问失败，崩溃，crash  所以尽量设置为nil  *这两个问题都很严重，所以请一定注意内存释放和不用过后设置为nil. 
在对象的 dealloc函数中释放对象所拥有的实例变量: [XXX release]; 在- (void)viewDidUnload中设置: XXX=nil　　//这个在ios6.0的时候已经遗弃掉了Deprecated
首先就列举下会使retaincount+1的操作： alloc, allocWithZone, new(带初始化)为对象分配内存 retaincount为1 copy, mutableCopy 复制一个实例,retaincount为1(被复制对象retaincount不变) retain retaincount+1 另外，名字中带有alloc, copy, retain 字串的函数也都认为会为引用计数加1。。 使retaincount-1的操作： release 　　 基本上我只用这个  autorelease 这个我基本不用，很不稳定（不过可以和NSAutoreleasePool一起用似乎效果不错，后面会有介绍；不过我不喜欢）　　　　　　　　　　　　
今天2013-8-8,我重新标记下：现在我很多时候都用了autorelease，有时也用release，不过这两个最好不要太多的用在一起，容易导致混淆的；现在我基本上是函数内部的局部变量有可能用到release：在函数内部初始化、使用赋值，然后立即release。
copy 和 retain 的区别(这个觉得网上某文章写的不错，摘抄下来了)
copy： 建立一个索引计数为1的对象，然后释放旧对象
retain：释放旧的对象，将旧对象的值赋予输入对象，再提高输入对象的索引计数为1
那上面的是什么该死的意思呢？
Copy其实是建立了一个相同的对象，而retain不是：
比如一个NSString对象，地址为0×1111，内容为@”STR”
Copy到另外一个NSString之后，地址为0×2222，内容相同，新的对象retain为1，旧有对象没有变化
retain到另外一个NSString之后，地址相同（建立一个指针，指针拷贝），内容当然相同，这个对象的retain值+1

copy是创建一个新对象，retain是创建一个指针，引用对象计数加1。Copy属性表示两个对象内容相同，新的对象retain为1 ，与旧有对象的引用计数无关，旧有对象没有变化。copy减少对象对上下文的依赖。
       retain属性表示两个对象地址相同（建立一个指针，指针拷贝），内容当然相同，这个对象的retain值+1也就是说，retain 是指针拷贝，copy 是内容拷贝。
 查看内存可以发现，string和stringＣopy指向的是同一块内存区域(又叫apple弱引用weak reference)，此时stringCopy的引用计数和string的一样都为２。而stringMCopy则是我们所说的真正意义上的复制，系统为其分配了新内存，但指针所指向的字符串还是和string所指的一样。
当然在ios中并不是所有的对象都支持copy，mutableCopy，遵守NSCopying 协议的类可以发送copy消息，遵守NSMutableCopying 协议的类才可以发送mutableCopy消息。假如发送了一个没有遵守上诉两协议而发送 copy或者 mutableCopy,那么就会发生异常。但是默认的ios类并没有遵守这两个协议。如果想自定义一下copy 那么就必须遵守NSCopying,并且实现 copyWithZone: 方法，如果想自定义一下mutableCopy 那么就必须遵守NSMutableCopying,并且实现 mutableCopyWithZone: 方法。

对于系统的非容器类对象，我们可以认为，如果对一不可变对象复制，copy是指针复制（浅拷贝）和mutableCopy就是对象复制（深拷贝）。如果是对可变对象复制，都是深拷贝，但是copy返回的对象是不可变的。
对于容器而言，其元素对象始终是指针复制。如果需要元素对象也是对象复制，就需要实现深拷贝。

对象生命周期(alloc,init,retain,release,autorelease)
1. 对于alloc/new/copy/mutablecopy产生的对象要负责release掉,因为这些方法会加引用计数.
2. 其它方法创建的对象,如类工厂方法(+), (id)以及带error的,产生的引用不需要主动释放(如果没有主动retain的话).
3. 函数返回值.如在函数中定义的变量需要返回给调用者,则使用autorelease方法.

属性@property与内存管理:
eg:如果很多函数都需要改变这个对象，或这个函数会触发很多次，建议使用属性。
关于assign、retain和copy：
      assign是系统默认的属性特性，它几乎适用于OC的所有变量类型。对于非对象类型的变量，assign是唯一可选的 特性。但是如果你在引用计数下给一个对象类型的变量声明为assign，那么你会在编译的时候收到一条来自编译器的警告。因为assign对于在引用计数下的对象特性，只创建了一个弱引用（也就是平时说的浅复制）。这样使用变量会很危险。当你release了前一个对象的时候，被赋值的对象指针就成了无头指针了。因此在为对象类型的变量声明属性的时候，尽量少（或者不要）使用assign。

二、继承 

protocal在三种情况中需要用到：

需要声明别的类期望完成的方法时
在隐藏自身类的情况下声明该类对象的接口时
在某些没有继承关系的类之间获取其之间的相似性，即两个类之间没有继承关系，但是都需要实现同样的方法时，就可通过代理来实现。
protocal文件中只是定义一些方法，当你在类中实现了这个protocal时，你就需要补充这些方法，系统会自动调用这些方法
protocal中方法分为@required和@optional，其中在@required下的方法必须实现，@optional中方法是选择性实现，也可不实现。

下面以一个简单实例说明protocal的用法(OS X下）在iOS下同样使用

一、新建一个Objective-C class，命名为iOSCoder

1、在iOSCoder@end后面定义一个Protocal，命名为MyProtocalDelegate，并声明@required和@optional方法

2、在#import后声明@protocal MyProtocalDelegate

3、在interface中声明属性@property(nonatomic,assign) id<MyProtocalDelegate>   delegate;


整个.h文件如下
#import <Cocoa/Cocoa.h>
 
@protocol MyProtocalDelegate;
 
@interface iOSCoder : NSObject
//声明delegate属性
@property(nonatomic,assign) id<MyProtocalDelegate>   delegate;
 
@end
//定义Protocal
@protocol MyProtocalDelegate <NSObject>
//必须实现方法
@required
-(void)StartObjectiveC;
-(void)StartPrograming;
//选择实现方法
@optional
-(void)StartJavaScript;
-(void)StartPython;
 
@end
二、在需要用到iOSCoder类的文件中，声明并进行初始化
如果要用到iOSCoder中的delegate，则必须在.h文件中进行声明，声明格式

@interface 类名:继承类<MyProtocalDelegate>

定义iOSCoder对象

iOSCoder *ios = [[iOSCoder alloc] init];
    ios.delegate = self;
    if ([ios respondsToSelector:@selector(StartObjectiveC)]) {
        [self StartObjectiveC];
    }
    if ([ios respondsToSelector:@selector(StartPrograming)]) {
        [self StartPrograming];
    }
实现required方法

-(void) StartObjectiveC
{
    NSLog(@"@required,StartObjectiveC");
}
-(void)StartPrograming
{
    NSLog(@"@required,StartPrograming");
     
}
附：在iOS ViewController中使用时

假设A要跳转到B页面时需要在B页面中实现A中的Protocal方法

.h文件
#import <UIKit/UIKit.h>
@class AViewController;
@protocol ADelegate <NSObject>
 
- (void) AMethod
 
@end
@interface AViewController : UIViewController
{
     id<ADelegate> _delegate;
     
}
@property(nonatomic,assign)id<ADelegate> delegate;
@end
在页面跳转之前加上


if (_delegate && [_delegate respondsToSelector:@selector(AMethod)]) {
          [_delegate AMethod];
     }
在B页面中声明代理<ADelegate>,实现AMethod方法，实例化A对象，并设置代理
则在B界面会调用AMethod方法，即完成了Protocal的实现

三、字典（java中没有字典的含义）

dictionary是由键-对象组成的数据集合。正如在词典中查找单词的定义一样，可通过对象的键从objective-c词典中获取所需的值。

词典中的键必须是单值的，尽管它们通常是字符串，但还可以是任何对象类型。和键关联的值可以是任何对象类型，但它们不能为nil。

下面是一个使用词典的类:
NSDictionary *tires = [NSDictionary  dictionaryWithObjectsAndKeys :  
                            @"front-left",@"t1" , @"front-right",@"t2" ,  
                            @"back-left",@"t3" , @"back-right",@"t4" ,nil];  
  
    //display immutable dictionary  
    NSLog(@"t1: %@",[tires objectForKey: @"t1"]);  
    NSLog(@"t2: %@",[tires objectForKey: @"t2"]);  
    NSLog(@"t3: %@",[tires objectForKey: @"t3"]);  
    NSLog(@"t4: %@",[tires objectForKey: @"t4"]);  
  
    //mutable dictionary  
    NSMutableDictionary *glossary = [NSMutableDictionary dictionary];  
  
    //Store three entries in the glossary  
    //use setObject:forKey: method to set key/value  
    [glossary setObject: @"A class defined so other classes can inherit from it"  
                 forKey: @"abstract class"];  
    [glossary setObject: @"To implment all the methods defined in a protocol"  
                 forKey: @"adopt"];  
    [glossary setObject: @"Storing an object for later use"  
                 forKey: @"archiving"];  
  
    //Retrieve and display them  
    //use objectForKey:key method to retrieve the value  
    NSLog(@"abstract class: %@",[glossary objectForKey: @"abstract class"]);  
    NSLog(@"adopt: %@",[glossary objectForKey: @"adopt"]);  
    NSLog(@"archiving: %@",[glossary objectForKey: @"archiving"]); 

四、集合（集合我不怎么用 你可以看一下）


五、线程

在Objective-C中，有三种多线程机制，一种是NSThread,一种是NSOperation，一种是GCD。
NSThread属性和方法：
类方法
[NSThread detachNewThreadSelector:@selector(threadInMainMethod:) toTarget:self withObject:nil];
实例方法
NSThread* myThread = [[NSThread alloc] initWithTarget:self selector:@selector(threadInMainMethod:) object:nil];
  [myThread start]; 
隐式生成一个线程
      [obj performSelectorInBackground:@selector(threadMe) withObject:nil];

NSOperation属性和方法：
并发执行
 
       并发执行你需要重载如下4个方法
     //执行任务主函数，线程运行的入口函数
    - (void)start 
       //是否允许并发，返回YES，允许并发，返回NO不允许。默认返回NO
    -(BOOL)isConcurrent 
    - (BOOL)isExecuting
     //是否已经完成，这个必须要重载，不然放在放在NSOperationQueue里的NSOpertaion不能正常释放。
   - (BOOL)isFinished
 
   比如TestNSOperation:NSOperaion 重载上述的4个方法，
   声明一个NSOperationQueue, NSOperationQueue *queue = [[[NSOperationQueue alloc ] init] autorelease];
  [queue addOperation:testNSoperation];
  它会自动调用TestNSOperation里的 start函数，如果需要多个NSOperation,你需要设置queue的一些属性，如果多个NSOperation之间有依赖关系，也可以设置
 
非并发执行
   -(void)main
    只需要重载这个main方法就可以了。 
1.3、GCD 
Main queue（主线程，与UI相关必须采用）
运行在主线程,由dispatch_get_main_queue
      Serial quque(private dispatch queue)挨个执行的，FIFO
      Concurrent queue(global dispatch queue)
      可以同时运行多个任务,每个任务的启动时间是按照加入queue的顺序,结束的顺序依赖各自的任务.使用dispatch_get_global_queue获得.
      如果某个ViewController里运行了一个Thread，Thread还没结束的时候，Thread不结束，ViewController一直保留，不会执行dealloc方法。
        dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
        NSURL * url = [NSURL URLWithString:@"http://s10.sinaimg.cn/middle/49fe0488na6e45cca1da9&690&690"];
        NSData * data = [[NSData alloc] initWithContentsOfURL:url];
        UIImage * image = [[UIImage alloc] initWithData:data];
        if ( data != nil ) {
            dispatch_async(dispatch_get_main_queue(), ^{
                self.imgView.image = image;
            });
        }
    });
    dispatch_group 控制一个队列，在UI显示的时候，统一处理，
       dispatch_barrier_async 参考：http://www.2cto.com/kf/201209/157722.html
    http://marshal.easymorse.com/archives/4519
    NSOperation: http://blog.sina.com.cn/s/blog_65de545001019t6v.html
       dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dispatch_group_t group = dispatch_group_create();
    dispatch_group_async(group, queue, ^{
        [NSThread sleepForTimeInterval:1];
        NSLog(@"group 1");
    });
    dispatch_group_async(group, queue, ^{
        [NSThread sleepForTimeInterval:1];
        NSLog(@"group 2");
    });
    dispatch_group_async(group, queue, ^{
        [NSThread sleepForTimeInterval:1];
        NSLog(@"group 3");
    });
    dispatch_group_notify(group, dispatch_get_main_queue(), ^{
        NSLog(@"update UI");
    });   


GCD多线程编程方法主要基于下面几个属性和方法：

易用: GCD比之thread跟简单易用。由于GCD基于work unit而非像thread那样基于运算，所以GCD可以控制诸如等待任务结束、监视文件描述符、周期执行代码以及工作挂起等任务。基于block的血统导致它能极为简单得在不同代码作用域之间传递上下文。
效率: GCD被实现得如此轻量和优雅，使得它在很多地方比之专门创建消耗资源的线程更实用且快速。这关系到易用性：导致GCD易用的原因有一部分在于你可以不用担心太多的效率问题而仅仅使用它就行了。
性能: GCD自动根据系统负载来增减线程数量，这就减少了上下午切换以及增加了计算效率。
GCD对象被称为dispatch object。Dispatch object像Cocoa对象一样是引用计数的。使用dispatch_release和dispatch_retain函数来操作dispatch object的引用计数来进行内存管理。

但注意不像Cocoa对象，dispatch object并不参与垃圾回收系统，所以即使开启了ARC，你也必须手动管理GCD对象的内存。

Dispatch queues 和 dispatch sources（后面会介绍到）可以被挂起和恢复，可以有一个相关联的任意上下文指针，可以有一个相关联的任务完成触发函数。

Dispatch Queues

GCD的基本概念就是dispatch queue。dispatch queue是一个对象，它可以接受任务，并将任务以先到先执行的顺序来执行。dispatch queue可以是并发的或串行的。并发任务会像NSOperationQueue那样基于系统负载来合适地并发进行，串行队列同一时间只执行单一任务。

GCD中有三种队列类型：

The main queue: 与主线程功能相同。实际上，提交至main queue的任务会在主线程中执行。main queue可以调用dispatch_get_main_queue()来获得。因为main queue是与主线程相关的，所以这是一个串行队列。
Global queues: 全局队列是并发队列，并由整个进程共享。进程中存在三个全局队列：高、中（默认）、低三个优先级队列。可以调用dispatch_get_global_queue函数传入优先级来访问队列。
用户队列: 用户队列 (GCD并不这样称呼这种队列, 但是没有一个特定的名字来形容这种队列，所以我们称其为用户队列) 是用函数 dispatch_queue_create 创建的队列. 这些队列是串行的。正因为如此，它们可以用来完成同步机制, 有点像传统线程中的mutex。
创建队列 

要使用用户队列，我们首先得创建一个。调用函数dispatch_queue_create就行了。函数的第一个参数是一个标签，这纯是为了debug。Apple建议我们使用倒置域名来命名队列，比如“com.dreamingwish.subsystem.task”。这些名字会在崩溃日志中被显示出来，也可以被调试器调用，这在调试中会很有用。第二个参数目前还不支持，传入NULL就行了。

调用dispatch_async函数，传入一个队列和一个block。队列会在轮到这个block执行时执行这个block的代码。下面的例子是一个在后台执行一个巨长的任务：

 dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{

        [self goDoSomethingLongAndInvolved];

        NSLog(@"Done doing something long and involved");

});

dispatch_async 函数会立即返回, block会在后台异步执行。 

当然，通常，任务完成时简单地NSLog个消息不是个事儿。在典型的Cocoa程序中，你很有可能希望在任务完成时更新界面，这就意味着需要在主线 程中执行一些代码。你可以简单地完成这个任务——使用嵌套的dispatch，在外层中执行后台任务，在内层中将任务dispatch到main queue：

dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{

        [self goDoSomethingLongAndInvolved];

        dispatch_async(dispatch_get_main_queue(), ^{

            [textField setStringValue:@"Done doing something long and involved"];

        });

});

还有一个函数叫dispatch_sync，它干的事儿和dispatch_async相同，但是它会等待block中的代码执行完成并返回。结合 __block类型修饰符，可以用来从执行中的block获取一个值。例如，你可能有一段代码在后台执行，而它需要从界面控制层获取一个值。那么你可以使用dispatch_sync简单办到：

__block NSString *stringValue;

dispatch_sync(dispatch_get_main_queue(), ^{

        // __block variables aren't automatically retained

        // so we'd better make sure we have a reference we can keep

        stringValue = [[textField stringValue] copy];

});

[stringValue autorelease];

// use stringValue in the background now



我们还可以使用更好的方法来完成这件事——使用更“异步”的风格。不同于取界面层的值时要阻塞后台线程，你可以使用嵌套的block来中止后台线程，然后从主线程中获取值，然后再将后期处理提交至后台线程：

    dispatch_queue_t bgQueue = myQueue;

    dispatch_async(dispatch_get_main_queue(), ^{

        NSString *stringValue = [[[textField stringValue] copy] autorelease];

        dispatch_async(bgQueue, ^{

            // use stringValue in the background now

        });

    });

取决于你的需求，myQueue可以是用户队列也可以使全局队列。

不再使用锁（Lock）

用户队列可以用于替代锁来完成同步机制。在传统多线程编程中，你可能有一个对象要被多个线程使用，你需要一个锁来保护这个对象：

    NSLock *lock;

访问代码会像这样：

    - (id)something

    {

        id localSomething;

        [lock lock];

        localSomething = [[something retain] autorelease];

        [lock unlock];

        return localSomething;

    }



    - (void)setSomething:(id)newSomething

    {

        [lock lock];

        if(newSomething != something)

        {

            [something release];

            something = [newSomething retain];

            [self updateSomethingCaches];

        }

        [lock unlock];

    }

使用GCD，可以使用queue来替代：

    dispatch_queue_t queue;

要用于同步机制，queue必须是一个用户队列，而非全局队列，所以使用usingdispatch_queue_create初始化一个。然后可以用dispatch_async 或者 dispatch_sync将共享数据的访问代码封装起来：

    - (id)something

    {

        __block id localSomething;

        dispatch_sync(queue, ^{

            localSomething = [something retain];

        });

        return [localSomething autorelease];

    }



    - (void)setSomething:(id)newSomething

    {

        dispatch_async(queue, ^{

            if(newSomething != something)

            {

                [something release];

                something = [newSomething retain];

                [self updateSomethingCaches];

            }

        });

    }

 值得注意的是dispatch queue是非常轻量级的，所以你可以大用特用，就像你以前使用lock一样。

实际上，使用GCD途径有几个好处：

平行计算: 注意在第二个版本的代码中， -setSomething:是怎么使用dispatch_async的。调用 -setSomething:会立即返回，然后这一大堆工作会在后台执行。如果updateSomethingCaches是一个很费时费力的任务，且调用者将要进行一项处理器高负荷任务，那么这样做会很棒。
安全: 使用GCD，我们就不可能意外写出具有不成对Lock的代码。在常规Lock代码中，我们很可能在解锁之前让代码返回了。使用GCD，队列通常持续运行，你必将归还控制权。
控制: 使用GCD我们可以挂起和恢复dispatch queue，而这是基于锁的方法所不能实现的。我们还可以将一个用户队列指向另一个dspatch queue，使得这个用户队列继承那个dispatch queue的属性。使用这种方法，队列的优先级可以被调整——通过将该队列指向一个不同的全局队列，若有必要的话，这个队列甚至可以被用来在主线程上执行 代码。
集成: GCD的事件系统与dispatch queue相集成。对象需要使用的任何事件或者计时器都可以从该对象的队列中指向，使得这些句柄可以自动在该队列上执行，从而使得句柄可以与对象自动同步。


