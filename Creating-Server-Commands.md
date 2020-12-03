# ![](https://cdn0.iconfinder.com/data/icons/HDRV/32/Grey_Server_B.png) How-to
Commands can be created in mod/QCom.cpp & mod/QCom.h. First, you must declare the command in mod/QCom.cpp using ncommand, formatted according to the command format below. Then, you can use QSERV_CALLBACK to call on your command like in the example below. You will also need to declare your command in QCom.h otherwise it won't compile. You can also reference other commands if you need help figuring out how to do certain things.

## Command format 
    ncommand("command", "command description/usage", minimum command privilege, callback, # of variables in cmd);
    
    QSERV_CALLBACK callback(p) {
        
        //command action(s)
  
    }

### example in file mod/QCom.cpp:

    ncommand("echo", "\f7Broadcast a message to all players. Usage: #echo <message>", PRIV_MASTER, echo_cmd, 1);

    QSERV_CALLBACK echo_cmd(p) {
        if(strlen(fulltext) > 0) {
            defformatstring(msg)("\f7%s", fulltext);
            out(ECHO_SERV, "%s", msg); 
        } else {
            sendf(CMD_SENDER, 1, "ris", N_SERVMSG, CMD_DESC(cid)); //sends command description 
        }
    }

### example in file mod/QCom.h

    extern QSERV_CALLBACK echo_cmd(p);