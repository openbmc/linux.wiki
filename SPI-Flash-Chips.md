This page lists the SPI flash chips and which systems they are in. It is intended to allow us to test the different variants.

To collect data, log on to a machine and type `dmesg | grep smc`.

| Model         | Size | Manufacturer |  Kernel                     | Machine                  | Reporter      | 
| ------------- | ---- | ------------ | --------------------------- | ------------------------ | ------------- | 
| mx66l51235f   | 64   | Macronix     | 4.17.14-00166-gd5fe19c8442d | Palmetto (palm4)         | Joel          | 
| mx25l25635e   | 32   | Macronix     | 4.17.14-00166-gd5fe19c8442d | Palmetto (palm4) Romulus (ozrom1) | Joel          |
| n25q256a      | 32   | Micron       | 4.17.7-00158-g032f013a2041  | Romulus (ozrom2, ozrom3) | Joel          | 
| mx66l51235f   | 64   | Macronix     | 4.17.14-c71662c749dc66      | Romulus (ozrom2, ozrom3) | Joel          | 
| n25q512ax3    | 64   | Micron       | 4.17.14-c71662c749dc66      | Romulus (ozrom1)         | Joel          | 