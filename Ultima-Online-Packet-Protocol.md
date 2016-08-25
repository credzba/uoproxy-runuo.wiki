Ultima Online Protocol  
Data Types  
Encrypted Login Seed  

Packet ID     | Packet Name        | Length | Client | Server | Obsolete   
---------------- | -------------------- | -------- | -------- | -------- | ----------  
0x00 |Character Creation | 0x0068 | :+1:   | :-1:   | :-1:   
0x01|Logout|0x0005|:+1:|:-1:|:-1:
0x02|Request Movement|0x0007|:+1:|:-1:|:-1:
0x03|Speech|0x0000|:+1:|:-1:|:-1:
0x04|Request God Mode|0x0002|:+1:|:-1:|:-1:
0x05|Attack|0x0005|:+1:|:-1:|:-1:
0x06|Double Click|0x0005|:+1:|:-1:|:-1:
0x07|Take Object|0x0007|:+1:|:-1:|:-1:
0x08|Drop Object|0x000E|:+1:|:-1:|:-1:
0x09|Single Click|0x0005|:+1:|:-1:|:-1:
0x0A|Edit|0x000B|:+1:|:-1:|:-1:
0x0B|Edit Area|0x010A|:+1:|:-1:|:-1:
0x0C|Tile Data|0x0000|:+1:|:-1:|:-1:
0x0D|NPC Data|0x0003|:-1:|:-1:|:+1:
0x0E|Edit Template Data|0x0000|:+1:|:-1:|:-1:
0x0F|Paperdoll (Old)|0x003D|:+1:|:-1:|:-1:
0x10|Hue Data|0x00D7|:+1:|:-1:|:-1:
0x11|Mobile Stats|0x0000|:+1:|:-1:|:-1:
0x12|God Command|0x0000|:+1:|:-1:|:-1:
0x13|Equip Item Request|0x000A|:+1:|:-1:|:-1:
0x14|Change Elevation|0x0006|:+1:|:-1:|:-1:
0x15|Follow|0x0009|:+1:|:-1:|:-1:
0x16|Request Script Names|0x0001|:+1:|:-1:|:-1:
0x17|Script Tree Command|0x0000|:+1:|:-1:|:-1:
0x18|Script Attach|0x0000|:+1:|:-1:|:-1:
0x19|NPC Conversation Data|0x0000|:+1:|:-1:|:-1:
0x1A|Show Item|0x0000|:+1:|:-1:|:-1:
0x1B|Login Confirm|0x0025|:+1:|:-1:|:-1:
0x1C|Text|0x0000|:+1:|:-1:|:-1:
0x1D|Destroy|0x0005|:+1:|:-1:|:-1:
0x1E|Animate|0x0004|:+1:|:-1:|:-1:
0x1F|Explode|0x0008|:+1:|:-1:|:-1:
0x20|Teleport|0x0013|:+1:|:-1:|:-1:
0x21|Block Movement|0x0008|:+1:|:-1:|:-1:
0x22|Accept Movement/Resync Request|0x0003|:+1:|:-1:|:-1:
0x23|Drag Item|0x001A|:+1:|:-1:|:-1:
0x24|Open Container|0x0007|:+1:|:-1:|:-1:
0x25|Object to Object|0x0014|:+1:|:-1:|:-1:
0x26|Old Client|0x0005|:+1:|:-1:|:-1:
0x27|Get Item Failed|0x0002|:+1:|:-1:|:-1:
0x28|Drop Item Failed|0x0005|:+1:|:-1:|:-1:
0x29|Drop Item OK|0x0001|:+1:|:-1:|:-1:
0x2A|Blood|0x0005|:+1:|:-1:|:-1:
0x2B|God Mode|0x0002|:+1:|:-1:|:-1:
0x2C|Death|0x0002|:+1:|:-1:|:-1:
0x2D|Health|0x0011|:+1:|:-1:|:-1:
0x2E|Equip Item|0x000F|:+1:|:-1:|:-1:
0x2F|Swing|0x000A|:+1:|:-1:|:-1:
0x30|Attack OK|0x0005|:+1:|:-1:|:-1:
0x31|Attack End|0x0001|:+1:|:-1:|:-1:
0x32|Hack Mover|0x0002|:+1:|:-1:|:-1:
0x33|Group|0x0002|:+1:|:-1:|:-1:
0x34|Client Query|0x000A|:+1:|:-1:|:-1:
0x35|Resource Type|0x028D|:+1:|:-1:|:-1:
0x37|Move Object|0x0008|:+1:|:-1:|:-1:
0x38|Follow Move|0x0007|:+1:|:-1:|:-1:
0x39|Groups|0x0009|:+1:|:-1:|:-1:
0x3A|Skills|0x0000|:+1:|:-1:|:-1:
0x3B|Accept Offer|0x0000|:+1:|:-1:|:-1:
0x3C|Container Contents|0x0000|:+1:|:-1:|:-1:
0x3D|Ship|0x0002|:+1:|:-1:|:-1:
0x3E|Versions|0x0025|:+1:|:-1:|:-1:
0x3F|Update Statics|0x0000|:+1:|:-1:|:-1:
0x40|Update Terrain|0x00C9|:+1:|:-1:|:-1:
0x41|Update Tiledata|0x0000|:+1:|:-1:|:-1:
0x42|Update Art|0x0000|:+1:|:-1:|:-1:
0x43|Update Anim|0x0229|:+1:|:-1:|:-1:
0x44|Update Hues|0x02C9|:+1:|:-1:|:-1:
0x45|Ver OK|0x0005|:+1:|:-1:|:-1:
0x46|New Art|0x0000|:+1:|:-1:|:-1:
0x47|New Terrain|0x000B|:+1:|:-1:|:-1:
0x48|New Anim|0x0049|:+1:|:-1:|:-1:
0x49|New Hues|0x005D|:+1:|:-1:|:-1:
0x4A|Destroy Art|0x0005|:+1:|:-1:|:-1:
0x4B|Check Ver|0x0009|:+1:|:-1:|:-1:
0x4C|Script Names|0x0000|:+1:|:-1:|:-1:
0x4D|Script File|0x0000|:+1:|:-1:|:-1:
0x4E|Light Change|0x0006|:+1:|:-1:|:-1:
0x4F|Sunlight|0x0002|:+1:|:-1:|:-1:
0x50|Board Header|0x0000|:+1:|:-1:|:-1:
0x51|Board Message|0x0000|:+1:|:-1:|:-1:
0x52|Post Message|0x0000|:+1:|:-1:|:-1:
0x53|Login Reject|0x0002|:+1:|:-1:|:-1:
0x54|Sound|0x000C|:+1:|:-1:|:-1:
0x55|Login Complete|0x0001|:+1:|:-1:|:-1:
0x56|Map Command|0x000B|:+1:|:-1:|:-1:
0x57|Update Regions|0x006E|:+1:|:-1:|:-1:
0x58|New Region|0x006A|:+1:|:-1:|:-1:
0x59|New Context FX|0x0000|:+1:|:-1:|:-1:
0x5A|Update Context FX|0x0000|:+1:|:-1:|:-1:
0x5B|Game Time|0x0004|:+1:|:-1:|:-1:
0x5C|Restart Ver|0x0002|:+1:|:-1:|:-1:
0x5D|Pre Login|0x0049|:+1:|:-1:|:-1:
0x5E|Server List|0x0000|:+1:|:-1:|:-1:
0x5F|Add Server|0x0031|:+1:|:-1:|:-1:
0x60|Server Remove|0x0005|:+1:|:-1:|:-1:
0x61|Destroy Static|0x0009|:+1:|:-1:|:-1:
0x62|Move Static|0x000F|:+1:|:-1:|:-1:
0x63|Area Load|0x000D|:+1:|:-1:|:-1:
0x64|Area Load Request|0x0001|:+1:|:-1:|:-1:
0x65|Weather Change|0x0004|:+1:|:-1:|:-1:
0x66|Book Contents|0x0000|:+1:|:-1:|:-1:
0x67|Simple Edit|0x0015|:+1:|:-1:|:-1:
0x68|Script LS Attach|0x0000|:+1:|:-1:|:-1:
0x69|Friends|0x0000|:+1:|:-1:|:-1:
0x6A|Friend Notify|0x0003|:+1:|:-1:|:-1:
0x6B|Key Use|0x0009|:+1:|:-1:|:-1:
0x6C|Target|0x0013|:+1:|:-1:|:-1:
0x6D|Music|0x0003|:+1:|:-1:|:-1:
0x6E|Animation|0x000E|:+1:|:-1:|:-1:
0x6F|Trade|0x0000|:+1:|:-1:|:-1:
0x70|Effect|0x001C|:+1:|:-1:|:-1:
0x71|Bulletin Board|0x0000|:+1:|:-1:|:-1:
0x72|Combat|0x0005|:+1:|:-1:|:-1:
0x73|Ping|0x0002|:+1:|:-1:|:-1:
0x74|Shop Data|0x0000|:+1:|:-1:|:-1:
0x75|Rename MOB|0x0023|:+1:|:-1:|:-1:
0x76|Server Change|0x0010|:+1:|:-1:|:-1:
0x77|Naked MOB|0x0011|:+1:|:-1:|:-1:
0x78|Equipped MOB|0x0000|:+1:|:-1:|:-1:
0x79|Resource Query|0x0009|:+1:|:-1:|:-1:
0x7A|Resource Data|0x0000|:+1:|:-1:|:-1:
0x7B|Sequence|0x0002|:+1:|:-1:|:-1:
0x7C|Object Picker|0x0000|:+1:|:-1:|:-1:
0x7D|Picked Object|0x000D|:+1:|:-1:|:-1:
0x7E|God View Query|0x0002|:+1:|:-1:|:-1:
0x7F|God View Data|0x0000|:+1:|:-1:|:-1:
0x80|Account Login Request|0x003E|:+1:|:-1:|:-1:
0x81|Account Login OK|0x0000|:+1:|:-1:|:-1:
0x82|Account Login Failed|0x0002|:+1:|:-1:|:-1:
0x83|Account Delete Character|0x0027|:+1:|:-1:|:-1:
0x84|Change Character Password|0x0045|:+1:|:-1:|:-1:
0x85|Delete Character Failed|0x0002|:+1:|:-1:|:-1:
0x86|All Characters|0x0000|:+1:|:-1:|:-1:
0x87|Send Resources|0x0000|:+1:|:-1:|:-1:
0x88|Open Paperdoll|0x0042|:+1:|:-1:|:-1:
0x89|Corpse Equipment|0x0000|:+1:|:-1:|:-1:
0x8A|Trigger Edit|0x0000|:+1:|:-1:|:-1:
0x8B|Display Sign|0x0000|:+1:|:-1:|:-1:
0x8C|Server Redirect|0x000B|:+1:|:-1:|:-1:
0x8D|Unused3|0x0000|:+1:|:-1:|:-1:
0x8E|Move Character|0x0000|:+1:|:-1:|:-1:
0x8F|Unused4|0x0000|:+1:|:-1:|:-1:
0x90|Open Course Gump|0x0013|:+1:|:-1:|:-1:
0x91|Post Login|0x0041|:+1:|:-1:|:-1:
0x92|Update Multi|0x0000|:+1:|:-1:|:-1:
0x93|Book Header|0x0063|:+1:|:-1:|:-1:
0x94|Update Skill|0x0000|:+1:|:-1:|:-1:
0x95|Hue Picker|0x0009|:+1:|:-1:|:-1:
0x96|Game Central Monitor|0x0000|:+1:|:-1:|:-1:
0x97|Move Player|0x0002|:+1:|:-1:|:-1:
0x98|MOB Name|0x0000|:+1:|:-1:|:-1:
0x99|Target Multi|0x001A|:+1:|:-1:|:-1:
0x9A|Text Entry|0x0000|:+1:|:-1:|:-1:
0x9B|Request Assistance|0x0102|:+1:|:-1:|:-1:
0x9C|Assist Request|0x0135|:+1:|:-1:|:-1:
0x9D|GM Single|0x0033|:+1:|:-1:|:-1:
0x9E|Shop Sell|0x0000|:+1:|:-1:|:-1:
0x9F|Shop Offer|0x0000|:+1:|:-1:|:-1:
0xA0|Server Select|0x0003|:+1:|:-1:|:-1:
0xA1|HP Health|0x0009|:+1:|:-1:|:-1:
0xA2|Mana Health|0x0009|:+1:|:-1:|:-1:
0xA3|Fat Health|0x0009|:+1:|:-1:|:-1:
0xA4|Hardware Info|0x0095|:+1:|:-1:|:-1:
0xA5|Web Browser|0x0000|:+1:|:-1:|:-1:
0xA6|Message|0x0000|:+1:|:-1:|:-1:
0xA7|Request Tip|0x0004|:+1:|:-1:|:-1:
0xA8|Server List|0x0000|:+1:|:-1:|:-1:
0xA9|Character List|0x0000|:+1:|:-1:|:-1:
0xAA|Current Target|0x0005|:+1:|:-1:|:-1:
0xAB|String Query|0x0000|:+1:|:-1:|:-1:
0xAC|String Response|0x0000|:+1:|:-1:|:-1:
0xAD|Speech Unicode|0x0000|:+1:|:-1:|:-1:
0xAE|Text Unicode|0x0000|:+1:|:-1:|:-1:
0xAF|Death Animation|0x000D|:+1:|:-1:|:-1:
0xB0|Generic Gump|0x0000|:+1:|:-1:|:-1:
0xB1|Generic Gump Trigger|0x0000|:+1:|:-1:|:-1:
0xB2|Chat Message|0x0000|:+1:|:-1:|:-1:
0xB3|Chat Text|0x0000|:+1:|:-1:|:-1:
0xB4|Target Object List|0x0000|:+1:|:-1:|:-1:
0xB5|Open Chat|0x0040|:+1:|:-1:|:-1:
0xB6|Help Request|0x0009|:+1:|:-1:|:-1:
0xB7|Help Text|0x0000|:+1:|:-1:|:-1:
0xB8|Character Profile|0x0000|:+1:|:-1:|:-1:
0xB9|Features|0x0003|:+1:|:-1:|:-1:
0xBA|Pointer|0x0006|:+1:|:-1:|:-1:
0xBB|Account ID|0x0009|:+1:|:-1:|:-1:
0xBC|Game Season|0x0003|:+1:|:-1:|:-1:
0xBD|Client Version|0x0000|:+1:|:-1:|:-1:
0xBE|Assist Version|0x0000|:+1:|:-1:|:-1:
0xBF|Generic Command|0x0000|:+1:|:-1:|:-1:
0xC0|Hued FX|0x0024|:+1:|:-1:|:-1:
0xC1|Localized Text|0x0000|:+1:|:-1:|:-1:
0xC2|Unicode Text Entry|0x0000|:+1:|:-1:|:-1:
0xC3|Global Queue|0x0000|:+1:|:-1:|:-1:
0xC4|Semivisible|0x0006|:+1:|:-1:|:-1:
0xC5|Invalid Map|0x00CB|:+1:|:-1:|:-1:
0xC6|Invalid Map Enable|0x0001|:+1:|:-1:|:-1:
0xC7|Particle Effect|0x0031|:+1:|:-1:|:-1:
0xC8|Change Update Range|0x0002|:+1:|:-1:|:-1:
0xC9|Trip Time|0x0006|:+1:|:-1:|:-1:
0xCA|UTrip Time|0x0006|:+1:|:-1:|:-1:
0xCB|Global Queue Count|0x0007|:+1:|:-1:|:-1:
0xCC|Localized Text Plus String|0x0000|:+1:|:-1:|:-1:
0xCD|Unknown God Packet|0x0001|:+1:|:-1:|:-1:
0xCE|IGR Client|0x0000|:+1:|:-1:|:-1:
0xCF|IGR Login|0x004E|:+1:|:-1:|:-1:
0xD0|IGR Configuration|0x0000|:+1:|:-1:|:-1:
0xD1|IGR Logout|0x0002|:+1:|:-1:|:-1:
0xD2|Update Mobile|0x0019|:+1:|:-1:|:-1:
0xD3|Show Mobile|0x0000|:+1:|:-1:|:-1:
0xD4|Book Info|0x0000|:+1:|:-1:|:-1:
0xD5|Unknown Client Packet|0x0000|:+1:|:-1:|:-1:
0xD6|Mega Cliloc|0x0000|:+1:|:-1:|:-1:
0xD7|AOS Command|0x0000|:+1:|:-1:|:-1:
0xD8|Custom House|0x0000|:+1:|:-1:|:-1:
0xD9|Spy on Client|0x010C|:+1:|:-1:|:-1:
0xDA|Mahjong|0x0000|:+1:|:-1:|:-1:
0xDB|Character Transfer Log|0x0000|:+1:|:-1:|:-1:
