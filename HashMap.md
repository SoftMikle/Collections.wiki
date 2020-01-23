# HashMap

![Maps interface dependency](https://gist.github.com/SoftMikle/a6f77a57e0a30c218996d2ee8de3aced/raw/3e097b40d9fb77b54d9fe32dee0be363eccbad64/collections.png)


All the Collections in Java are advanced arrays of Object types with special behaviour and some joint interfaces. 
In general they divide on 2 groups via implemented interfaces: Maps and Collections. 
As for Hashmap, it belongs to the Map-implemented collections, it means to have an access to the values inside this 
collection required to have the key to this concret value:

## Interface Map<K,V>
        
Here K - non-primitive type of keys, V - non-primitive type of values.
First of all i want to remind, that the best case to use Collections is via their interfaces, so creation of HashMap 
will look like:

        `Map<int, String> hashMap = new HashMap<int, String>(); // starting java8 types in second diamond-operator are not obligatory`

## Keys<K>:

To get some value from HashMap requred a unique object, it could be null also, but ony 1 key could be null.

## Values<V>:

As Values could be a lot of nulls and different same objects.

## Main methods of HashMap:

### Map interface methods:
* Value put(key, value) - Puts the value into the HashMap and saving it`s key to have acces to value.
* void putAll(Map<K, V> map) - Puts all the values in HashMap if the Map<K, V> is compatible with existing HashMap.
* Value get(key) - Returns Value value object, if there are matches of key.
* int size() - Returns the size of the HashMap (number of key-values).
* boolean containsKey(key) - Returning true if key exists in the HashMap.
* boolean containsValue(value) - Returning true if value exists in the HashMap.
* Value remove(key) - Removes key-value pair if key exists in HashMap.
* Set entrySet(entry) - Returns HashMap as a Set<Entry<K, V>> of Entry<K, V>* Objects. Using to iterate HashMap (1).
* Set keySet() - Returns Set<K> of keys from used HashMap.
* Collection values() - Returns Collection<V> of values from used HashMap.
* boolean isEmpty() - It checks that the map is empty. If there are no any key-value exsisting in the Map then this function returns true, in other case - false.
* void cleaR() - removes all key + value pairs from the HashMap.
        
### HashMap internal methods:
* boolean remove(key) ||** remove(key, value) - Removes pair key-value by key or by kay and value comparing.
* boolean replace(key, newValue) ||** replace(key, oldValue, newValue) - Replaces value by key or by kay and old value.
* Value putIfAbsent(key, value) - Puts the value into the HashMap if the key not exists in the HashMap.
* Value getOrDefault(key, defaultValue) - Returns value, if there are matches of key, in other case returns default.

> Here '*' - Entry<K, V> - special object implemented of the the java.util.Map.Entry interface, easy way ty accsess to key + value pair. 

> '**' - || is used for showing other signature of method

## Some axamples of code

        `       
        double objectMass = 100;

        Planet mercury = new Planet("Mercury", 3.303e+23, 2.4397e6);
        Planet venus = new Planet("Venus", 4.869e+24, 6.0518e6);
        Planet earth = new Planet("Earth", 5.976e+24, 6.37814e6);

        Map<Integer, Planet> planets = new HashMap<>();
        planets.put(0, mercury);
        planets.put(2,venus);
        planets.put(4,earth);

        Planet planet = new Planet();

        PlanetReporter planetReporter = new PlanetReporter();

        for (int i = 2; i < 5; i += 2) {
            planet = planets.get(i);
            planetReporter.reportGravityStatus(planet, objectMass);
        }

        Result:

        The weight of the object on the Mercury surface is 370.36260439401343
        The weight of the object on the Venus surface is 887.2827710252276
        The weight of the object on the Earth surface is 980.4239265885132
        `
