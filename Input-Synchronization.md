Client uses this method to pull physics/control synchronization data from server packet.

```cpp
void Entity::receiveServerPhysicsPositions(DbPacket &pak)
{
    int num_missed;
    Vector3 server_pos;
    Vector3 loc2;
    ControlStateChange *reprocess_iter;
    Vector3 vc1;
    Vector3 vc2;
    float client_serv_diff;

    int loc1=-1;
    bool v3 = pak.GetBits( 1);
    if ( v3 || pak.GetBits( 1) )
        loc1 = pak.GetBits( 16);
    if ( v3 ) {
        for(int i=0; i<3; ++i)
            vc1.values[i]=pak.GetF32();
        for(int i=0; i<3; ++i)
            vc2.values[i]=pak.GetF32_optional();
    }
    if ( ( loc1 < 0 ) || ( pak.pkt_id <= control_state.physics_packet_id ) )
        return;
    Opt28 &eb0_ref(control_state.current_EB0());
    control_state.physics_packet_id = pak.pkt_id;
    eb0_ref.mem_6 = loc1;                                         // store value received from server in member variable no.6 
    if ( !v3 ) {
        vc1 = control_state.prev_EB0().mem_0;                     // if server didn't pass those 2 Vectors to us,
        vc2 = control_state.prev_EB0().mem_3;                     // just copy previous values.
    }
    eb0_ref.mem_0 = vc1;                                          // write both vectors into current_EB0()
    eb0_ref.mem_3 = vc2;
    if ( !OptRel_A0_12D6560.pause )
        control_state.advanceEB0();                              // advance the EB0 storage slot, now the value from server is in control_state.prev_EB0().mem_6

    num_missed  = control_state.prev_EB0().mem_6;
    server_pos  = control_state.prev_EB0().mem_0;
    loc2        = control_state.prev_EB0().mem_3;

    reprocess_iter = control_state.csc_reprocess_list.head;
    while ( reprocess_iter ) {
        if (reprocess_iter->control_id == 8 && reprocess_iter->mem_2 == num_missed)       // find a control state change with Id==8, and the member 2 variable, the same as server's loc1
            break;                                                                        // looks like control_id==8 is kind of sync/commit point for state change stream.
        reprocess_iter = control_state.reprocess_erase(reprocess_iter);
    }
    if ( hasCurrentDoorAnim() || control_state.no_sync )
        return;

    if (( !reprocess_iter ) || ( reprocess_iter->mem_2 != num_missed ))                   
        return;
    if ( reprocess_iter->mem_69 & 1 )
        return;
    if ( reprocess_iter->client_pos == server_pos )                                      // if client-side calculated position in sync with received server position finish
        return;

    demo_timerel_12D6544 = OptRel_A0_12D6560.timerel_9C - reprocess_iter->abstime;        

    if ( control_state.controldebug ) {
        char buf[100];
        entDebug_42AD20(server_pos, 0xFFFF3333, server_pos+Vector3(0,100,0), -1);
        sprintf(buf, "%d : %1.2f", num_missed, server_pos.distance_to(reprocess_iter->client_pos));
        entDebug_42AF90(&server_pos, buf, 0);
    }
    if ( control_state.controldebug & 3 )
    {
        client_serv_diff=server_pos.distance_to(reprocess_iter->client_pos);
        VfPrintfWrapper(
                    "*************************************************************************************\n"
                    "*********************************** missed %5d ************************************\n"
                    "*************************************************************************************\n"
                    "* abs_time:   %d\n* server pos: %f, %f, %f\n* client pos: %f, %f, %f\n* diff:       %f\n"
                    "*************************************************************************************\n",
                    num_missed,
                    reprocess_iter->abs_time,
                    server_pos.x,
                    server_pos.y,
                    server_pos.z,
                    reprocess_iter->client_pos.x,
                    reprocess_iter->client_pos.y,
                    reprocess_iter->client_pos.z,
                    client_serv_diff);
    }
    control_state.csc_reprocess_list.head = reprocess_iter->next;
    control_state.deleteFromReprocessAndCheck(reprocess_iter); //", 0, ".\\entity\\entrecv.c", 2688) )
    func449EF0(&server_pos, &loc2);
}
```