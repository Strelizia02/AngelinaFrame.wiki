```java
    public static void main(String[] args) {
        EventSource source = EventSource.getInstance();
        
        Listener listener1 = event -> {
            if (event.equals("aaa"))
            System.out.println("listen1 " + event);
        };
        
        source.registerEventListener(listener1);
        Listener listener2 = event -> {
            if (event.equals("bbb")) {
                System.out.println("listen2 " + event);
            }
        };
        
        source.registerEventListener(listener2);
        source.handle("aaa");
        source.handle("bbb");
        source.deregisterEventListener(listener1);
        source.handle("aaa");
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

    public Set<Listener> listenerSet = new HashSet<>();

    public void registerEventListener(Listener listener) {
        if (listener != null) {
            listenerSet.add(listener);
        }
    }

    public void handle(String message) {
        for (Listener l: listenerSet) {
            l.callback(message);
        }
    }

    public void deregisterEventListener(Listener listener) {
        if (listener != null) {
            listenerSet.remove(listener);
        }
    }
}

interface Listener {
    void callback(String message);
}

```