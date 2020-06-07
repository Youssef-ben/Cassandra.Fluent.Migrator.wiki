# Supported Types

Until now the library supports the know types by the official [Cassanda C# Driver](https://docs.datastax.com/en/developer/csharp-driver/3.15/features/datatypes/).

|  CQL3 data type       |   C# type             | 
|-----------------------|-----------------------|
|  ascii                |   string              |
|  bigint               |   long                |
|  blob                 |   byte[]              |
|  boolean              |   bool                |
|  counter              |   long                |
|  custom               |   byte[]              |
|  date                 |   LocalDate           |
|  decimal              |   decimal             |
|  double               |   double              |
|  float                |   float               |
|  inet                 |   IPAddress           |
|  int                  |   int                 |
|  list                 |   IEnumerable<T>      |
|  map                  |   IDictionary<K, V>   |
|  set                  |   IEnumerable<T>      |
|  smallint             |   short               |
|  text                 |   string              |
|  time                 |   LocalTime           |
|  timestamp            |   DateTimeOffset      |
|  timeuuid             |   TimeUuid            |
|  tinyint              |   sbyte               |
|  uuid                 |   Guid                |
|  varchar              |   string              |
|  varint               |   BigInteger          |