```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();
        Main main = new Main();
        String result = main.timeoutMethod(1000);
        System.out.println("方法实际耗时：" + (System.currentTimeMillis() - start) + "毫秒");
        System.out.println("结果：" + result);
    }

    private String timeoutMethod(int timeout) {
        String result;
        FutureTask<String> futureTask = new FutureTask<>(new Main()::unknowMethod);
        new Thread(futureTask).start();
        try {
            result = futureTask.get(timeout, TimeUnit.MILLISECONDS);
        } catch (TimeoutException e) {
            result = "超时";
        } catch (InterruptedException | ExecutionException e) {
            futureTask.cancel(true);
            result = "默认";
        }

        return result;
    }

    private String unknowMethod() {
        int time = 5000;
        System.out.println("任务将耗时： " + time + "毫秒");
        try {
            Thread.sleep(time);
        } catch (Exception ignored) {
        }
        return "获得方法执行后的返回值";
    }

}
```