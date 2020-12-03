The entire server can be configured in config/server-init.cfg. Most of the options have comments explaining what they do, so just read and configure. If you wish to use the "/auth" command and authkeys, configuration instructions can be found in config/users.cfg. If at any time you wish to change your server configuration without restarting the server, read the instructions in config/modifier.cfg.

The maprotation is controlled by maprotation rules, a rule can look like this:

    maprotation "?mode " $maprotation


## You need the following commands:

* lockmaprotation (0 not locked, 1 locked but master can change, 2 locked but admin can change)
* maprotationreset (reset all rotations at start)
* maprotation (define a rotation rule)

## Example Rule
Rules are built-on like this
* maprotationreset (first, reset all rotations)
* maprotation command
* mode rule (eg ?ffa)
* assigned maprotation (variable)

Here are some example rules:

*Rule(s) for an InstaCTF Rotation (only allow InstaCTF on $ctfmaps)*

    lockmaprotation 2
    maprotationreset
    maprotation "?instactf " $ctfmaps

*Rule(s) for an Coop-Edit Server (only allow coop-edit, but on every map)*

    lockmaprotation 2
    maprotationreset
    maprotation "?coop"

*Rule(s) for an Duelserver (all maps / modes in default rotation, but no coop)*

    lockmaprotation 2
    maprotationreset
    maprotation "?ffa ?insta ?effic ?tac" $ffamaps
    maprotation "?ctf ?hold ?protect" $ctfmaps
    maprotation "?regencapture ?capture" $capturemaps

*Rule(s) for an Instacoop Server (Allows clients to recieve fully calclighted maps from the server and play insta on them with locked rotation on listed maps)*
_You should store the mapname1.ogz and mapname2.ogz maps in QServCollect/packages/base, also ensure instacoop 1 is set in the server-init.cfg_

    instacoopmaps = [
        mapname1 mapname2
    ]

    lockmaprotation 2
    maprotationreset
    maprotation "?coop" $instacoopmaps