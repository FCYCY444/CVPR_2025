# CVPR_2025

## 范围与统计

本仓库仅根据本次新上传的两份 CVPR 2025 清单从空仓库开始建立：

- `开源代码清单(20261130-084413).md`：冠层图方向，**32 条**项目记录
- `开源代码清单(20261130-084416).md`：叶面斑块方向，**49 条**项目记录

原始记录 81 条，按上游 `owner/repo` 地址去重后有 **62 个不同项目**，19 条跨方向重复：`GETA`、`MDP`、`FDConv`、`GCNet`、`BoltzFormer`、`FIMA-Q`、`OverLoCK`、`MobileMamba`、`DeepCompress-ViT`、`cropr`、`QwT`、`APHQ-ViT`、`MambaVision`、`MambaOut`、`GroupMamba`、`DBPS`、`HVI-CIDNet`、`quart-depth`、`DarkIR`。重复项目只建立一个文件夹，同时保留两个研究方向。

经核对原仓库的许可证文件及相关说明，**39 个**项目已按各自许可条件完成公开源码快照保存，**23 个**未核实再分发许可的项目只保留来源链接和信息，不复制源代码。所有项目目录沿用清单中的原名，未额外增加清单主表外的项目。

> 本仓库是一个集中管理的 GitHub 项目**源码快照与索引**，不是 GitHub 原生 Fork；项目版权、许可证、代码版本及第三方依赖均以原作者信息为准。

## 62 个独立项目

| 项目目录 | 论文编号 | 两份清单对应方向 | 上游 GitHub 地址 | 许可证状态 | 保存方式 |
| --- | --- | --- | --- | --- | --- |
| [SGP](./SGP/) | C25-2025 | 冠层图 | [wangkunyu241/SGP](https://github.com/wangkunyu241/SGP) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [GETA](./GETA/) | C25-1657 | 冠层图、叶面斑块 | [microsoft/GETA](https://github.com/microsoft/GETA) | MIT | 已复制源码 |
| [MDP](./MDP/) | C25-1854 | 冠层图、叶面斑块 | [NVlabs/MDP](https://github.com/NVlabs/MDP) | Apache-2.0；含 HALP 相关代码，README 限制其非商业研究/评估用途 | 已复制源码 |
| [FDConv](./FDConv/) | C25-0192 | 冠层图、叶面斑块 | [Linwei-Chen/FDConv](https://github.com/Linwei-Chen/FDConv) | MIT | 已复制源码 |
| [GCNet](./GCNet/) | C25-2418 | 冠层图、叶面斑块 | [gyyang23/GCNet](https://github.com/gyyang23/GCNet) | MIT | 已复制源码 |
| [BoltzFormer](./BoltzFormer/) | C25-2711 | 冠层图、叶面斑块 | [microsoft/BoltzFormer](https://github.com/microsoft/BoltzFormer) | Apache-2.0 | 已复制源码 |
| [FIMA-Q](./FIMA-Q/) | C25-2211 | 冠层图、叶面斑块 | [ShiheWang/FIMA-Q](https://github.com/ShiheWang/FIMA-Q) | Apache-2.0 | 已复制源码 |
| [DINO_Teacher](./DINO_Teacher/) | C25-0972 | 冠层图 | [TRAILab/DINO_Teacher](https://github.com/TRAILab/DINO_Teacher) | Apache-2.0 | 已复制源码 |
| [DEIM](./DEIM/) | C25-0708 | 冠层图 | [Intellindust-AI-Lab/DEIM](https://github.com/Intellindust-AI-Lab/DEIM) | Apache-2.0 | 已复制源码 |
| [OverLoCK](./OverLoCK/) | C25-1358 | 冠层图、叶面斑块 | [LMMMEng/OverLoCK](https://github.com/LMMMEng/OverLoCK) | Apache-2.0 | 已复制源码 |
| [MobileMamba](./MobileMamba/) | C25-0640 | 冠层图、叶面斑块 | [lewandofskee/MobileMamba](https://github.com/lewandofskee/MobileMamba) | MIT | 已复制源码 |
| [FRACAL](./FRACAL/) | C25-0019 | 冠层图 | [kostas1515/FRACAL](https://github.com/kostas1515/FRACAL) | Apache-2.0 | 已复制源码 |
| [point2rbox-v2](./point2rbox-v2/) | C25-2519 | 冠层图 | [VisionXLab/point2rbox-v2](https://github.com/VisionXLab/point2rbox-v2) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [AODRaw](./AODRaw/) | C25-1150 | 冠层图 | [lzyhha/AODRaw](https://github.com/lzyhha/AODRaw) | LICENSE: CC BY-NC 4.0；README: CC BY-NC-SA 4.0（上游条款描述不一致；均限制商业用途） | 已复制源码 |
| [DeepCompress-ViT](./DeepCompress-ViT/) | C25-0009 | 冠层图、叶面斑块 | [ML-Security-Research-LAB/DeepCompress-ViT](https://github.com/ML-Security-Research-LAB/DeepCompress-ViT) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [cropr](./cropr/) | C25-0082 | 冠层图、叶面斑块 | [benbergner/cropr](https://github.com/benbergner/cropr) | MIT | 已复制源码 |
| [QwT](./QwT/) | C25-0485 | 冠层图、叶面斑块 | [wujx2001/QwT](https://github.com/wujx2001/QwT) | Apache-2.0 | 已复制源码 |
| [APHQ-ViT](./APHQ-ViT/) | C25-2192 | 冠层图、叶面斑块 | [GoatWu/APHQ-ViT](https://github.com/GoatWu/APHQ-ViT) | Apache-2.0 | 已复制源码 |
| [OWOBJ](./OWOBJ/) | C25-2659 | 冠层图 | [AI4Math-ShanZhang/OWOBJ](https://github.com/AI4Math-ShanZhang/OWOBJ) | Apache-2.0（上游文件名为 LICENCE） | 已复制源码 |
| [Generalized-Diffusion-Detector](./Generalized-Diffusion-Detector/) | C25-0638 | 冠层图 | [heboyong/Generalized-Diffusion-Detector](https://github.com/heboyong/Generalized-Diffusion-Detector) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [SE-COT](./SE-COT/) | C25-2682 | 冠层图 | [ZZ2490/SE-COT](https://github.com/2490o/SE-COT) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [AeroGen](./AeroGen/) | C25-1891 | 冠层图 | [Sonettoo/AeroGen](https://github.com/Sonettoo/AeroGen) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [SearchDet_Long_Tail_Object_Detection](./SearchDet_Long_Tail_Object_Detection/) | C25-1801 | 冠层图 | [Mankeerat/SearchDet_Long_Tail_Object_Detection](https://github.com/Mankeerat/SearchDet) | MIT（原仓库已迁移至 Mankeerat/SearchDet） | 已复制源码 |
| [MambaVision](./MambaVision/) | C25-0632 | 冠层图、叶面斑块 | [NVlabs/MambaVision](https://github.com/NVlabs/MambaVision) | NVIDIA Source Code License-NC（非商业研究/评估；附带再分发条件） | 已复制源码 |
| [MambaOut](./MambaOut/) | C25-2514 | 冠层图、叶面斑块 | [yuweihao/MambaOut](https://github.com/yuweihao/MambaOut) | Apache-2.0 | 已复制源码 |
| [GroupMamba](./GroupMamba/) | C25-1746 | 冠层图、叶面斑块 | [Amshaker/GroupMamba](https://github.com/Amshaker/GroupMamba) | MIT | 已复制源码 |
| [DBPS](./DBPS/) | C25-1643 | 冠层图、叶面斑块 | [Qinrong-NKU/DBPS](https://github.com/Qinrong-NKU/DBPS) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [HVI-CIDNet](./HVI-CIDNet/) | C25-2384 | 冠层图、叶面斑块 | [Fediory/HVI-CIDNet](https://github.com/Fediory/HVI-CIDNet) | MIT | 已复制源码 |
| [quart-depth](./quart-depth/) | C25-1771 | 冠层图、叶面斑块 | [shawnricecake/quart-depth](https://github.com/shawnricecake/quart-depth) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [ReRAW](./ReRAW/) | C25-0081 | 冠层图 | [SonyResearch/ReRAW](https://github.com/SonyResearch/ReRAW) | MIT | 已复制源码 |
| [DarkIR](./DarkIR/) | C25-0454 | 冠层图、叶面斑块 | [cidautai/DarkIR](https://github.com/cidautai/DarkIR) | MIT | 已复制源码 |
| [P2RLoss](./P2RLoss/) | C25-1217 | 冠层图 | [Elin24/P2RLoss](https://github.com/Elin24/P2RLoss) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [UCOD-DPL](./UCOD-DPL/) | C25-2392 | 叶面斑块 | [Heartfirey/UCOD-DPL](https://github.com/Heartfirey/UCOD-DPL) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [PolarNeXt](./PolarNeXt/) | C25-1857 | 叶面斑块 | [Sun15194/PolarNeXt](https://github.com/Sun15194/PolarNeXt) | Apache-2.0 | 已复制源码 |
| [WPFormer](./WPFormer/) | C25-2393 | 叶面斑块 | [yfhdm/WPFormer](https://github.com/fengyan-cv/WPFormer) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [Foveated-Instance-Segmentation](./Foveated-Instance-Segmentation/) | C25-2563 | 叶面斑块 | [SAI-Lab-NYU/Foveated-Instance-Segmentation](https://github.com/SAI-Lab-NYU/Foveated-Instance-Segmentation) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [DALE](./DALE/) | C25-0448 | 叶面斑块 | [lxFang2022/DALE](https://github.com/lxFang2022/DALE) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [RUE](./RUE/) | C25-1639 | 叶面斑块 | [Qinrong-NKU/RUE](https://github.com/Qinrong-NKU/RUE) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [EASE](./EASE/) | C25-0401 | 叶面斑块 | [xiaohainku/EASE](https://github.com/xiaohainku/EASE) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [SCSegamba](./SCSegamba/) | C25-1325 | 叶面斑块 | [Karl1109/SCSegamba](https://github.com/Karl1109/SCSegamba) | Apache-2.0 | 已复制源码 |
| [MaSS13K](./MaSS13K/) | C25-2295 | 叶面斑块 | [xiechenxi99/MaSS13K](https://github.com/xiechenxi99/MaSS13K) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [POT](./POT/) | C25-2103 | 叶面斑块 | [jianwang91/POT](https://github.com/jianwang91/POT) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [WSSS-PCRE](./WSSS-PCRE/) | C25-2367 | 叶面斑块 | [xxf011/WSSS-PCRE](https://github.com/xxf011/WSSS-PCRE) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [Dinomaly](./Dinomaly/) | C25-0575 | 叶面斑块 | [guojiajeremy/Dinomaly](https://github.com/guojiajeremy/Dinomaly) | Apache-2.0 | 已复制源码 |
| [SegMAN](./SegMAN/) | C25-0486 | 叶面斑块 | [yunxiangfu2001/SegMAN](https://github.com/yunxiangfu2001/SegMAN) | Apache-2.0 | 已复制源码 |
| [MCADS-Decoder](./MCADS-Decoder/) | C25-2165 | 叶面斑块 | [saadwazir/MCADS-Decoder](https://github.com/saadwazir/MCADS-Decoder) | GPL-3.0 | 已复制源码 |
| [ROS-SAM](./ROS-SAM/) | C25-1747 | 叶面斑块 | [ShanZard/ROS-SAM](https://github.com/ShanZard/ROS-SAM) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [CSC-PA](./CSC-PA/) | C25-0375 | 叶面斑块 | [shdkdh/CSC-PA](https://github.com/shdkdh/CSC-PA) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [UniVAD](./UniVAD/) | C25-0559 | 叶面斑块 | [FantasticGNU/UniVAD](https://github.com/FantasticGNU/UniVAD) | CC BY-NC-SA 4.0（署名、非商业、相同方式共享） | 已复制源码 |
| [AA-CLIP](./AA-CLIP/) | C25-1400 | 叶面斑块 | [Mwxinnn/AA-CLIP](https://github.com/Mwxinnn/AA-CLIP) | Apache-2.0 | 已复制源码 |
| [vCLR](./vCLR/) | C25-2694 | 叶面斑块 | [Visual-AI/vCLR](https://github.com/Visual-AI/vCLR) | MIT | 已复制源码 |
| [LPOSS](./LPOSS/) | C25-1830 | 叶面斑块 | [vladan-stojnic/LPOSS](https://github.com/vladan-stojnic/LPOSS) | MIT | 已复制源码 |
| [MaskAdapter](./MaskAdapter/) | C25-1099 | 叶面斑块 | [hustvl/MaskAdapter](https://github.com/hustvl/MaskAdapter) | Apache-2.0 | 已复制源码 |
| [ExCEL](./ExCEL/) | C25-2408 | 叶面斑块 | [zwyang6/ExCEL](https://github.com/zwyang6/ExCEL) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [BHViT](./BHViT/) | C25-0498 | 叶面斑块 | [IMRL/BHViT](https://github.com/IMRL/BHViT) | MIT | 已复制源码 |
| [AnomalyNCD](./AnomalyNCD/) | C25-0700 | 叶面斑块 | [HUST-SLOW/AnomalyNCD](https://github.com/HUST-SLOW/AnomalyNCD) | MIT | 已复制源码 |
| [cups](./cups/) | C25-0603 | 叶面斑块 | [visinf/cups](https://github.com/visinf/cups) | Apache-2.0 | 已复制源码 |
| [EdgeTAM](./EdgeTAM/) | C25-2789 | 叶面斑块 | [facebookresearch/EdgeTAM](https://github.com/facebookresearch/EdgeTAM) | Apache-2.0 | 已复制源码 |
| [LiVOS](./LiVOS/) | C25-1291 | 叶面斑块 | [uncbiag/LiVOS](https://github.com/uncbiag/LiVOS) | MIT | 已复制源码 |
| [Samba](./Samba/) | C25-0643 | 叶面斑块 | [Jia-hao999/Samba](https://github.com/Jia-hao999/Samba) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [rip_currents](./rip_currents/) | C25-0414 | 叶面斑块 | [Irikos/rip_currents](https://github.com/Irikos/rip_currents) | 未核实明确的源码再分发授权 | 仅保存来源链接 |
| [SSP](./SSP/) | C25-1966 | 叶面斑块 | [FraunhoferIVI/SSP](https://github.com/FraunhoferIVI/SSP) | CC BY-NC-SA 4.0（署名、非商业、相同方式共享） | 已复制源码 |

## 授权与完整性说明

- `AODRaw` 上游 LICENSE 使用 **CC BY-NC 4.0**，但 README 描述为 **CC BY-NC-SA 4.0**；两者不完全一致。原文件不作修改，使用与再分发前应由原作者确认适用条款，且均包含非商业限制。
- `MambaVision` 为 **NVIDIA Source Code License-NC**，允许在保留许可证与署名的条件下再分发，但限制为非商业研究或评估；`UniVAD`、`SSP` 为 **CC BY-NC-SA 4.0**。
- `MDP` 根目录 LICENSE 为 **Apache-2.0**，但 README 特别注明 HALP 相关代码只允许非商业研究与评估；其他第三方代码亦应单独核对许可。
- `MCADS-Decoder` 为 **GPL-3.0**，再分发需遵守其源码和许可义务；其余各项目的 MIT、Apache-2.0 等声明保持不变。
- 旧地址 `ZZ2490/SE-COT` 迁移至 `2490o/SE-COT`；`yfhdm/WPFormer` 迁移至 `fengyan-cv/WPFormer`；`Mankeerat/SearchDet_Long_Tail_Object_Detection` 迁移至 `Mankeerat/SearchDet`。原项目目录名不变，两个地址均记录在 [projects.csv](./projects.csv) 中。
- 没有明确再分发授权的 23 个项目，其目录仅提供 `SOURCE.md` 来源说明，不将原作者源码重新发布到此公开仓库。
- 每个源码项目保留上游许可证与原有说明，并增设 `UPSTREAM_COMMIT.txt` 记录导入时的 Git 提交 SHA。导入的是当时默认分支的浅克隆快照，不保证完全对应 CVPR 2025 论文版。
- 超过 20 MiB 的文件、Git LFS 对象、权重、外部数据集、子模块和上游完整 Git 提交历史可能未被复制。详细遗漏请见 [导入报告](./import-reports/fresh-cvpr2025-import.md)。
- 清单中提及的本地路径 `D:\mianyeman\paper\CVPR2025\参考代码` 不会被本次 GitHub 操作修改。

**导入结果：** [GitHub Actions 成功运行](https://github.com/FCYCY444/CVPR_2025/actions/runs/46384761865)，39 个项目源码已分别提交，23 个许可未核实的项目只保存来源链接。导入报告记录上游提交 SHA 与 8 个超过 20 MiB 的省略文件。

## 索引与报告

- [项目去重索引 projects.csv](./projects.csv)
- [源码导入目标清单](./.github/fresh-cvpr2025-import.tsv)
- [源码导入报告](./import-reports/fresh-cvpr2025-import.md)
- [其他待核实的论文与代码入口](./unverified-sources.md)
