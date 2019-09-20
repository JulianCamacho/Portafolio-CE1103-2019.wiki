## Singleton
* Permite restringir la instanciación de una clase. Únicamente se puede instanciar un solo objeto.
* Es de gran utilidad para situaciones en las que crear varias instancias resulta caro, cuando un punto de acceso es costoso y limitado como en un servidor, esto para que no se sobrecargue.
* También puede ser usado para proteger un recurso costoso.

public class Singleton{  
---- private static Singleton instance = null;  

---- private Singleton(){  
---- }  
---- public void doSomething(){  
---- }  
---- public static synchronized Singleton getInstance(){  
-------- if (instance == null)  
------------ instance = new Singleton();  
-------- return instance;  
---- }  
}    

Main:  
Singleton.getInstance().doSomething();  
Singleton var = Singleton.getInstance();  