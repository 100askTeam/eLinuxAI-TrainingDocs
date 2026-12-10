---
sidebar_position: 4
---

# AI Cube FAQ

## 1 AI Cube Problems {#1-ai-cube使用问题}

**Notes**: 1, Before using AI Cube, you must place the monthly license in the AI Cube installation directory.

2, AI Cube in the running environment must install dotnet 7.x SDK, and configure the appropriate environment variables.

3. After problems occur, you can view the AI_Matrix.log log information in the AI Cube installation directory, and you can send the log information to Canaan technical personnel for troubleshooting.

Problem 1: AI Cube is dead when opening the page.

![start_error](../../../../../../../docs/CanaanK230/part2/part4/${images}/start_cube.png)

Answer: You need to place the monthly license in the AI Cube installation directory.

Question 2: AI Cube opened and the license prompt appears.

![license_error](../../../../../../../docs/CanaanK230/part2/part4/${images}/license_error.jpg)

Answer: AI Cube internally uses license verification mechanism, to enter AI Cube requires the authorization license of the month. Users can contact [Developersupport@canaan-creative.com](mailto:Developersupport@canaan-creative.com) Send us an email requesting the license for the month, our professional team will provide you with license support.

Issue 3: Flashback and no response occurs when running AI Cube.

A: When you encounter flashback problem, first follow the [AI Cube User Guide](https://kendryte-download.canaan-creative.com/developer/common/AI_Cube_V1.2用户指南.pdf) Check that the Nvidia graphics driver and dotnet are installed correctly.

Second, the following may be the reasons:

- AI Cube first starts with a wait, and users can manually run AI Cube.exe in the AI Cube directory to speed up the opening.
- There is no libomp.dll in system system32. [github issue](https://github.com/kendryte/nncase/issues/451) Resolving the problem
- The dotnet environment variable is not configured correctly. Users can add the environment variable in the system environment variable section, for example, "C:&#92;Program Files&#92;dotnet&#92;sdk&#92;7.0.406"

![dotnet environment variables](../../../../../../../docs/CanaanK230/part2/part4/${images}/dotnet_env_var.png)