Permissions for version 0.3.5

Permissions are written as eg. `movecraft.bypasslock`  

`movecraft.createsign` permissions are only required if `RequireCreatePerm` in the main config is `true`

By altering the craft configs to contain `requiresSpecificPerms: false` you can leave out the part that specifies the craft type.  
eg. `movecraft.crew.command`
***
* movecraft  
  * bypasslock  
  * createsign  
    * commander
    * crew
    * [craftType]  
    * subcraftrotate  
    * contacts  
    * status  
    * speed  
    * remote  
    * staticmove  
    * relativemove  
    * teleport  
    * helm  
    * cruise  
    * ascend  
    * descend  
    * director  
      * aa  
      * cannons
  * [craftType]
    * crew  
      * command  
      * pilot  
      * director  
        * aa  
        * cannons  
      * repair - To Be Implemented
      * loader - To Be Implemented
      * join   - To Be Implemented
    * rotatesubcraft  
    * useremote  
    * movement  
      * ascend  
      * descend  
      * cruise  
      * rotate  
      * teleport  
      * relativemove  
      * staticmove