`public class ThreadLocalDemo {

//    private static  Integer num = 0;

    //这个代替上面的num,即每个线程里都有一个独立的num的副本,输出结果都为5,就是定义一个num的成员属性
    private static final ThreadLocal<Integer> local = new ThreadLocal<Integer>(){
        @Override
        protected Integer initialValue() {
            return 0;
        }
    };

    public static void main(String[] args) {
        Thread[] threads = new Thread[5];

        for (int i =0 ; i < 5; i++) {
            //λ(Lambda)表达式 Language Level 8
            threads[i] = new Thread( ()-> {
                int num = local.get().intValue();
                num+=5;
                System.out.println(Thread.currentThread().getName() + ":" + num);
            });
        }

        for (int i=0; i < 5; i++){
            threads[i].start();
        }

    }
}
`\
Thread-0:5\
Thread-1:5\
Thread-3:5\
Thread-2:5\
Thread-4:5\
