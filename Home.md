**Example:**

~~~java
System.out.println( "- Creating and initializing map:\n" );

final Map<String,Float> mMap = EnhancedMapUtils.putIntoMap( new TreeMap<String,Float>(), 
	"Vivian", 10f,
	"John", 0.5f,
	"Steve", 5f,
	"Nadir", 3f,
	"Esther", 4.5f
); 
	
System.out.println( EnhancedMapUtils.toString( 
	mMap, 
	"[", 
	" value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s' ", 
	"]"
) );
		
System.out.println( "\n- Adding more entries:\n" );
		
EnhancedMapUtils.putIntoMap( mMap,
	"Matt", 3.5f,
	"Lisa", 0f,
	"Paul", 9.75f
);
		
System.out.println( EnhancedMapUtils.toString( 
	mMap, 
	"[", 
	" value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s' ", 
	"]"
) );

System.out.println( "\n- Removing entries 'Vivian' and 'Nadir':\n" );

EnhancedMapUtils.remove( mMap, "Vivian", "Nadir" );

System.out.println( EnhancedMapUtils.toString( 
	mMap, 
	"[", 
	" value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s',\n", 
	"  value %2$s for key '%1$s' ", 
	"]"
) );
~~~

**Output**
~~~
- Creating and initializing map:

[ value 4.5 for key 'Esther',
  value 0.5 for key 'John',
  value 3.0 for key 'Nadir',
  value 5.0 for key 'Steve',
  value 10.0 for key 'Vivian' ]

- Adding more entries:

[ value 4.5 for key 'Esther',
  value 0.5 for key 'John',
  value 0.0 for key 'Lisa',
  value 3.5 for key 'Matt',
  value 3.0 for key 'Nadir',
  value 9.75 for key 'Paul',
  value 5.0 for key 'Steve',
  value 10.0 for key 'Vivian' ]

- Removing entries 'Vivian' and 'Nadir':

[ value 4.5 for key 'Esther',
  value 0.5 for key 'John',
  value 0.0 for key 'Lisa',
  value 3.5 for key 'Matt',
  value 9.75 for key 'Paul',
  value 5.0 for key 'Steve' ]

~~~