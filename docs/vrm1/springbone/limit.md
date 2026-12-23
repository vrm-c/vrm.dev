# VRMC_springBone_limit

仕様: https://github.com/vrm-c/vrm-specification/blob/master/specification/VRMC_springBone_limit-1.0/README.ja.md

## VRMC_springBone_limit とは？

`VRMC_springBone_limit` は、[`VRMC_springBone`](./index.md) のジョイントごとに角度制限を指定できる拡張です。
たとえば、髪が大きく揺れるのを抑制したり、衣装が一定の方向にだけ揺れるようにして貫通を抑えたりできます。

## リミットの種類

`VRMC_springBone_limit` では、コーンリミット・ヒンジリミット・球面リミットの3種類の角度制限を利用できます。

### コーンリミット

ジョイントの揺れの範囲を円錐状に制限します。

![コーンリミットの可動範囲](./cone-limit.png)

### ヒンジリミット

ジョイントを1本の軸の周りにだけ回転できるようにし、その回転角度を制限します。

![ヒンジリミットの可動範囲](./hinge-limit.png)

### 球面リミット

ジョイントのの2方向の傾きの上限を、それぞれPitchとYawで指定します。

![球面リミットの可動範囲](./spherical-limit.png)

## フォールバック

`VRMC_springBone_limit` は、 `VRMC_springBone` に対する前方互換性を持つ拡張です。
`VRMC_springBone` のみに対応するアプリケーションでは、通常のSpringBoneとして動作し、この拡張による角度制限は適用されませんが、モデル自体は問題なく読み込まれます。

## 対応している実装

:::warning

`VRMC_springBone_limit` は、策定されたばかりの拡張のため、多くの実装・アプリケーションがまだ対応していません。

:::

以下の実装で `VRMC_springBone_limit` がサポートされています。

- [UniVRM](https://github.com/vrm-c/UniVRM/)
- [@pixiv/three-vrm](https://github.com/pixiv/three-vrm)
