
Score: 秒間の実行回数

# 1 worker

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

# 4 worker

### SET
![image](https://cloud.githubusercontent.com/assets/18321787/21337125/df020332-c6ad-11e6-9246-7828d49e3446.png)
```
Byte	1B      1K      10K     100K    1M
goredis	44166	40245	30974	5928	882
redigo	47779	43089	23103	4236	518
radix	46525	43371	32088	7023	831
```

### GET
![image](https://cloud.githubusercontent.com/assets/18321787/21337132/e8e3f59a-c6ad-11e6-8ed8-cced7ae83130.png)
```
Byte	1B      10B     100B    1K      10K     100K    1M
goredis	50416	41467	36992	37527	24006	5001	792
redigo	54066	47587	38615	41009	30564	10462	1537
radix	54488	48568	38863	39815	32135	11599	1562
```

#### まとめ
並列数を上げた場合、ライブラリ間のScoreの違いがそのまま高くなった感じ

得意不得意は変わらない

# Redis Cluster

### SET
```
Byte	10B     1K      10K     100K
goredis	45628	40582	20918	3064
redigo	48304	43964	19902	2848
radix	37434	34601	18794	3415
```
![image](https://cloud.githubusercontent.com/assets/18321787/21380084/f4d309c0-c795-11e6-85f7-6c78dbb8adf0.png)

radixのScoreが低くて、goredisとredigoは大差ない感じ

ちなみにradixのv3ではclusterの実装も大きく変わっていたため、ここは改善されるかも？

