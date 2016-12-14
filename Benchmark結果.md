## 比較ライブラリ
- go-redis: https://github.com/go-redis/redis
- redigo: https://github.com/garyburd/redigo
- radix: https://github.com/mediocregopher/radix.v2

## 結果

今回の集計では、各Byte数に対して、10秒間ひたすらSET（GET）し、秒間の実行回数をScoreとした。

### SET

```
Byte	1B      10B     100B    1K      10K     100K    1M
goredis	24042	24067	23770	23314	19941	6054	854
redigo	26400	26284	25999	25467	17506	3367	470
radix	25975	26198	25106	24208	21081	6408	740
```
![SET](https://cloud.githubusercontent.com/assets/18321787/21172678/9c631fd4-c216-11e6-930f-e7404dd5f9db.png)

#### まとめ
1B ~ 1Kでは、redigoがScoreが高く、go-redisが低いが

10K ~ 1Mでは、redigoがScoreが低く、go-redisが高くなっている

radixは安定している。

### GET
```
Byte	1B      10B     100B    1K      10K     100K    1M
goredis	22085	20745	24915	22759	19930	5309	691
redigo	23689	23161	27200	24733	23889	9902	1888
radix	25324	22407	26902	24288	23540	10252	1953
```
![GET](https://cloud.githubusercontent.com/assets/18321787/21172695/b7bf965e-c216-11e6-8e96-3d08120a2719.png)

#### まとめ
終始、go-redisのScoreが若干低く、

10K ~ 1Mにかけては、go-redisが他の半分以下まで低くなっている
