The privilege system allows you to create groups of players with unique rights. Details about the privilege system are written [here](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Privileges-System).

**Privileges**

mail:mailboxSize,

mail:mailSendingDelaySeconds,

mail:remittanceMaxValue,

mail:packageMaxAmount,

mail:packageWithCODMaxValue,

mail:letterPostageValue,

mail:remittancePostagePercent,

mail:packagePostageValue,

mail:packageWithCODPostagePercent

_The type of value specified in brackets_

**Description**

"mail:mailboxSize" (int) -

Mailbox size. The maximum number of letters that a player can receive from other players. System mail (returns, etc.) ignore this parameter, but increase the counter of incoming messages. 

"mail:mailSendingDelaySeconds" (int) -

Cooldown of player mail sending in seconds. 

"mail:remittanceMaxValue" (long) -

Maximum amount of money transfer per mail. 

"mail:packageMaxAmount" (int) -

The maximum number of items in a package for a player. When set to "-1", the maximum stack size of the item will be used. 

"mail:packageWithCODMaxValue" (long) -

The maximum value of cash on delivery. 

"mail:letterPostageValue" (long) -

Postage for sending a letter. 

"mail:remittancePostagePercent" (int) -

Money transfer postage as a percentage of the transfer amount. 

"mail:packagePostageValue" (long) - 

Parcel sending postage. 

"mail:packageWithCODPostagePercent" (int) -

Commission on the sale of an item sent by cash on delivery as a percentage of the specified value. When sending a parcel by cash on delivery, the sender will be charged a postage for sending the parcel. 
