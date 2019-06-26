##  foreach & Iterator & ListIterator & keySet & entrySet()
```
import java.util.*;

/*高级for循环
支持迭代器的都支持高级for循环
* 格式：for(数据类型 变量名：被遍历的集合(collection)或数组){}
* 作用：对集合进行遍历，只能获取集合元素不能进行操作。
* */
/*迭代器：
* 迭代器除了遍历，还可以remove集合中的元素。
* 如果是ListIterator还可以进行增删改查的动作*/
public class ForEachDemo {
    private static void iteratorPrint(Iterator it){
        while(it.hasNext()){
            System.out.println(it.next());

        }
    }
    public static void main(String[] args) {
        ArrayList<String> arr = new ArrayList<String>();
        arr.add("guan");
        arr.add("jing");
        arr.add("dan");
        //使用foreach循环
        System.out.println("------------------foreach");
        for (String s:arr) {
            System.out.println(s);
        }

        //使用迭代器
        Iterator<String> it = arr.iterator();
        System.out.println("------------------迭代器");
        iteratorPrint(it);
        it.remove();//异常:IllegalStateException - 如果 next方法尚未被调用，或者 remove方法在上次调用 next方法之后已经被调用,报此异常。
        Iterator<String> it1 = arr.iterator();
        System.out.println("------------------迭代器移除最后一个元素");
        iteratorPrint(it1);
        ListIterator<String> lit = arr.listIterator();
        iteratorPrint(lit);
        //改
        lit.set("set");//用指定的元素替换由 next()或 previous()返回的最后一个元素，前面需要执行next或previous
        //增
        lit.add("dan");//执行过next()之后，再执行，在光标指向位置添加，若未执行过next，则添加到第一个位置
        ListIterator<String> lit1 = arr.listIterator();
        System.out.println("------------------set add");
        iteratorPrint(lit1);

        //map用foreach打印
        HashMap<Integer,String> map = new HashMap<Integer, String>();
        map.put(1,"a");
        map.put(2,"b");
        map.put(3,"c");
        //keySet()
        System.out.println("------------------keySet");
        Set<Integer> set = map.keySet();
        for (Integer in:set) {
            System.out.println(map.get(in));
        }
        //entrySet()
        System.out.println("------------------entrySet");
        for (Map.Entry<Integer,String> me: map.entrySet()) {
            System.out.println(me.getKey()+"==="+me.getValue());
        }
    }
}

```