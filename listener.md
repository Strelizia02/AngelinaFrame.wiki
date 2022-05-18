```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    private final static Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        Listener listener1 = event -> {
            if (event.equals("aaa")) {
                System.out.println("listen1 " + event);
                return event;
            } else {
                return null;
            }
        };
        Thread t = new Thread(){
            @Override
            public void run() {
                try {
                    Thread.sleep(2000);
                    System.out.println("发送bbb");
                    EventSource.getInstance().handle("bbb");
                    Thread.sleep(2000);
                    System.out.println("发送aaa");
                    EventSource.getInstance().handle("aaa");
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }

                super.run();
            }
        };
        EventSource.getInstance().registerEventListener(listener1, lock);
        t.start();
        synchronized (lock) {
            System.out.println("线程等待");
            lock.wait();
        }
    }
}

class EventSource {

    private static volatile EventSource instance;

    private EventSource(){}

    public static EventSource getInstance() {
        if (instance == null) {
            synchronized (EventSource.class) {
                if (instance == null) {
                    instance = new EventSource();
                }
            }
        }
        return instance;
    }

    public Map<Listener, Object> listenerSet = new HashMap<>();

    public void registerEventListener(Listener listener, Object o) {
        if (listener != null) {
            listenerSet.put(listener, o);
        }
    }

    public void handle(String message) {
        for (Listener l: listenerSet.keySet()) {
            String callback = l.callback(message);
            if (callback != null) {
                Object lock = listenerSet.get(l);
                synchronized (lock) {
                    System.out.println("唤起线程");
                    lock.notify();
                }
                listenerSet.remove(l);
            }
        }
    }
}

interface Listener {
    String callback(String message);
}
```