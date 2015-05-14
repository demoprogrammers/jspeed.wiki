# Route Rule
 1. In a nutshell 
   - like most modern mvc framework do we support brilliant route rule.
   first of all via .hataccess file on root folder or along to apache config every request come to 
   index.php then route module start to parse the url by route class.

 2. Detail 
  1. Rule 
   ex) localhost/User/Profile/123 
   - The route module parse every URL with splitting by '/' then returns all segments 
     usually first segment treated a controller second is an action third is unique parameter(usually int type) 
   - by the results route module search proper controller then execute it. 
  2. Extend Route class 
   - /core/engine/jspeed.route.php file is most high level class. every request are handled by this.
   - but, you can also extend this to define special definition. if you want to add Skin, Layout concept your own
     you can make it by extend it then just add the class to /core/engine/extend/route/ then 
     open the /core/config/init.php in this file line number 500 you can write some code.
     $this->route->load('your own class name') that's all.  
  3. Expert
   - 


 