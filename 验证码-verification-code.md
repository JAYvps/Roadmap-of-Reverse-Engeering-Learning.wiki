import java.util.Random;

public class hello {
    public static void main(String[] args) {
        char a[]=new char[52];           //定义一个长度为52的char类型数组存储0-51  52个大小写字母
        for (int i = 0; i < a.length; i++) {
            if(i<=25){                   //当i下标<=25时 也就是0-25  26个小写字母   97在ascll码表中对应'a'
                a[i]=(char)(i+97);       //循环到这里  i的值是26       
            }else{
                a[i]=(char)(65+i-26);    //65在ascll表中对应'A'，减去上面i循环的26
            }
        }
        String sum ="";
        Random r = new Random();          //随机数random
        for (int i = 0; i < 4; i++) {      
            int randomindex=r.nextInt(a.length);   //建立一个新的randomindex存储4次 a数组中的大小写字母
            sum=sum+a[randomindex];                //将提取到的字母放到字符串sum中
        }
        int num=r.nextInt(10);                      //生成10以内的随机数
        sum=sum+num;                                
        System.out.println(sum);                    //也存到sum里     代码示例 ySFt5
    }
}
