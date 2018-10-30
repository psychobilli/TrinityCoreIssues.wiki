

WotLK Test

    authserver.conf
        RealmServerPort: 3723
        LoginDatabaseInfo: 127.0.0.1;3306
    worldserver.conf
        LoginDatabaseInfo: 127.0.0.1;3306
        WorldDatabaseInfo: 127.0.0.1;3306
        CharacterDatabaseInfo: 127.0.0.1;3306
        WorldServerPort: 8084

WotLK Play

    authserver.conf
        RealmServerPort: 3723
        LoginDatabaseInfo: 127.0.0.1;3307
    worldserver.conf
        LoginDatabaseInfo: 127.0.0.1;3307
        WorldDatabaseInfo: 127.0.0.1;3307
        CharacterDatabaseInfo: 127.0.0.1;3307
        WorldServerPort: 8084

Legion Test

    bnetserver.conf
        BattlenetPort: 1119
        LoginREST.Port: 8081
        LoginDatabaseInfo: 127.0.0.1;3308
    worldserver.conf
        WorldServerPort: 8087
        InstanceServerPort: 8088
        LoginDatabaseInfo: 127.0.0.1;3308
        WorldDatabaseInfo: 127.0.0.1;3308
        CharacterDatabaseInfo: 127.0.0.1;3308
        HotfixDatabaseInfo: 127.0.0.1;3308
        WorldServerPort: 8084

