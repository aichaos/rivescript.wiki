Some useful code snippets for calling javascript functions

extracting a specific user variable and returning a string

```
> object whoami javascript
	
  // gets ALL uservars
  // let uservars = rs.getUservars(); 
  //let uid = rs.currentUser();
  
  let uservars = rs.getUservars(rs.currentUser())

  console.log("getgender");
  console.log("uservars", uservars)
  
  var sex = uservars.sex;
  
  switch (sex) {
  	case 1:
    	return "male"
      break;
      
  	case 2:
    	return "female"
      break;
      
    default:
    	return "unknown:" + gender;
  }
  
< object
 



> topic dev-intro inherits shared

  + start
  - gender is <call>whoami</call>
  
< topic

```

note this is basically the same as 

```
+ start
* <get sex> == 1 => "you're a guy!"
```


