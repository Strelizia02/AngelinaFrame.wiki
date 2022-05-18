```java
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        sendMessage();
        Event event = EventSource.waiter(message -> {
            if (message.getText.equals("aaa")) {
                System.out.println("listen1 " + message);
                return message;
            } else {
                return null;
            }
        });
        System.out.println("线程结束");
        System.out.println(event.getReplay());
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

    public Map<Listener, Event> listenerSet = new HashMap<>();

    public static Event waiter(Listener listener) throws InterruptedException {
        Event o = new Event();
        EventSource.getInstance().registerEventListener(listener, o);
        synchronized (o.getLock()) {
            System.out.println("线程等待");
            o.getLock().wait();
        }
        return o;
    }

    public void registerEventListener(Listener listener, Event o) {
        if (listener != null) {
            listenerSet.put(listener, o);
        }
    }

    public void handle(MessageInfo message) {
        for (Listener l: listenerSet.keySet()) {
            ReplayInfo callback = l.callback(message);
            if (callback != null) {
                Event event = listenerSet.get(l);
                synchronized (event.getLock()) {
                    System.out.println("唤起线程");
                    event.setReplay(callback);
                    event.getLock().notify();
                }
                listenerSet.remove(l);
            }
        }
    }
}

interface Listener {
    ReplayInfo callback(MessageInfo message);
}

class Event {
    private Object lock = new Object();
    private ReplayInfo replay;

    public Object getLock() {
        return lock;
    }

    public void setLock(Object lock) {
        this.lock = lock;
    }

    public ReplayInfo getReplay() {
        return replay;
    }

    public void setReplay(ReplayInfo replay) {
        this.replay = replay;
    }
}
```