# 组织仓库注册表（公开部分）

盘点日期：2026-12-01。依据组织可访问仓库元数据与默认分支 README。生命周期是治理分类，不等于 GitHub 的 archived 标志；非归档项目的生命周期需 Owner 确认，以下为建议或待确认。所有维护责任人尚待 Owner 确认，不将拥有访问权限视作负责维护。

| 公开仓库 | 默认分支 | GitHub 归档 | 生命周期 | 定位 / 环境（文档声明，非运行验证） |
| --- | --- | --- | --- | --- |
| [Organization-Specification](https://github.com/HUAT-FSAC/Organization-Specification) | main | 否 | Active（建议） | 组织治理；Markdown |
| [Guidance-Astro](https://github.com/HUAT-FSAC/Guidance-Astro) | main | 否 | Active（建议） | 官网与知识平台；Astro 7、Starlight、TS、Node ≥22、pnpm、Cloudflare Workers SSR |
| [.github](https://github.com/HUAT-FSAC/.github) | main | 否 | Maintenance（待确认） | 组织资料与公共配置；Markdown |
| [Selfhosted-Services](https://github.com/HUAT-FSAC/Selfhosted-Services) | main | 否 | 待确认 | 自托管服务；Docker Compose，实际服务状态待确认 |
| [fssim](https://github.com/HUAT-FSAC/fssim) | main | 否 | Reference（待确认） | 车赛仿真；Ubuntu 18.04、ROS Melodic、catkin |
| [Status-Panel-Python](https://github.com/HUAT-FSAC/Status-Panel-Python) | main | 否 | 待确认 | 车辆状态 Web 面板；Python ≥3.6、ROS launch |
| [Homework_Solution](https://github.com/HUAT-FSAC/Homework_Solution) | master | 否 | Reference（待确认） | 教学作业示例；具体工具链待确认 |
| [Online-Guidance](https://github.com/HUAT-FSAC/Online-Guidance) | main | 是 | Archived | 历史新人学习平台；README 提及 Netlify |
| [vehicle_localization](https://github.com/HUAT-FSAC/vehicle_localization) | transplant_imu_gps | 是 | Archived | 历史车辆定位；IMU/GPS 融合计划，构建环境待确认 |
| [failsafe](https://github.com/HUAT-FSAC/failsafe) | class | 否 | 待确认 | 定位、技术栈及运行环境待核实 |

公开记录仅列已确认公开资产；受限仓库的清单、内部关系与负责人须在有访问控制的内部记录中维护，不公开名称、链接或运行细节。内部清单存放位置待 Owner 确认。

## 分类

Active：持续开发；Maintenance：仅缺陷、安全、兼容维护；Reference：教学和技术参考；Archived：GitHub 已归档；待确认：证据不足。登记不触发任何 GitHub 归档、迁移、删除或权限操作。

## 已知关系与待确认

- Online-Guidance 与 Guidance-Astro 均定位学习/技术文档平台；正式迁移、数据完整性及历史代码继承尚待核实。
- fssim README 声明来源于 AMZ-Driverless 及 BITFSD 的仿真实现；当前项目是否与赛季工程直接集成尚待核实。
- 个人命名空间工程不自动成为组织仓库；正式主线、迁移关系和维护授权需要 Owner 确认。
- Owner 决策：确认非归档仓库生命周期及负责人；确认内部注册表的访问控制位置；核对运行依赖和历史关系。禁止依据名称推断已验证依赖。
