Sync time without satoshi index
-------------------------------

Sync times on ordinals.com from block 0 to 750000:


| date | sync time | commit | notes |
| --- | --- | --- | --- |
| 2022-11-24 | 11 hours 45 minutes | bad112f89594af399d3ce8b5a094a6c80289f4b1 | inscriptions disabled |


Sync Time with satoshi index
----------------------------

Sync times on ordinals.com from block 0 to 758607:

| date | sync time | change | commit |
| --- | --- | --- | --- |
| 2022-10-14 | 28 hours 11 minutes | initial benchmark | |
| 2022-10-15 |  27 hours 03 minutes | switched to two-phase commit | |
| 2022-10-26 | 17 hours 30 minutes | added caching updater, faster rarity check | |
| 2022-10-28 | 12 hours 15 minutes | fetch blocks in background | | 
| 2022-10-31 | 11 hours 33 minutes | speed up epoch construction | | 
| 2022-11-21 | 15 hours 50 minutes | performance regression | 3916d4b40a9bd2c7ec8f64e7993ade31e3418188 | 
| 2022-11-22 | 15 hours 23 minutes | track commit times | c25c380977daf75f794e314b7805639e260b7607 | 
| 2022-11-23 | 13 hours 58 minutes | non-zeroing redb | c3351fea120141ab4f8dea2bb22766d0350a08a3 |
| 2022-12-15 | 11 hours 13 minutes | inscriptions | 840859e9d8a36c19ef5dfab6a20265d2c58bd278 |
| 2022-01-08 | 16 hours 12 minutes | use value table | ff165d02ba5ba5ccce8e10f41f7809655f17f78c |
| 2022-01-09 | 14 hours 0 minutes | use value cache | bdafc127ecb3995e8d2af7d0f97b3eb57874600b |