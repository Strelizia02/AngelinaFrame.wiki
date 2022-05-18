```java
   import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Object lock = new Object();
        Listener listener1 = event -> {
            if (event.equals("aaa")) {
                System.out.println("listen1 " + event);
                return event;
            } else {
                return null;
            }
        };
        synchronized (lock) {
            lock.wait();
            EventSource.getInstance().handle("aaa");
        }

        EventSource.getInstance().registerEventListener(listener1, lock);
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
                listenerSet.get(l).notify();
                listenerSet.remove(l);
            }
        }
    }
}

interface Listener {
    String callback(String message);
}

```