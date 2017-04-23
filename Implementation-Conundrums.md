----
Entity position update in CoH is quite clever:
During update, it sends either 3 8-bit values, or 3 24-bit values
```cpp
[[PosUpdate]](Packet)
{
bits = Packet.GetBits(3);
if(bits==0)
    return;
full_update = bits==7;
shift = (bits-1);
if(full_update)
    Recv_X   = Packet.GetBits(24);
    num_bits = 24;
else
    Recv_X   = Packet.GetBits(8)<<shift;
    num_bits = 8;

Position_X = Replace_Bits(Old_Position_X,Recv_X,num_bits,shift);
[[RestoreAllBitsNewerThen]](Packet.id);
[[RecordAllChangedBitsId]](Packet.id);
Old_Position_X = Position_X
Float_Poistion_X = (Position_X-0x800000)/64.0f;
}
```

Problem:
* How to produce valid position updates? 
* What does the server needs to know? (entity model for each client, id of last update to each bit of position etc.)
* optimizing this for network efficiency 