# Statistics in Python (SiPy): Python-Based Statistical Graphical User Interface for Python

1. [[Genesis and History]]
1. [[Installation]]
1. [[How to Run SiPy]]
1. List of Commands
   1. [[Data Management]]: Importing and exporting data from external files
   1. Data Analysis: Analyzing the data using statistical and machine learning means
      1. [anova](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ANOVA) (Tests to compare means of 2 or more sets of observations)
      1. [category](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Category) (Tests for categorical data)
      1. [compute_effsize](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Compute_effsize) (Compute the effect size between 2 sets of observations)
      1. [correlate](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Correlate) (Correlate between 2 sets of observations)
      1. [describe](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Describe) (Describe the data)
      1. [mean](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Mean) (Calculate means of data)
      1. [normality](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Normality-Test) (Tests for normality)
      1. [plot](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Plotting) (Functions for plotting graphs)
      1. [regress](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Regression) (Relationship between dependent and independent variables)
      1. [survival](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Survival) (Functions for survival analysis)
      1. [ttest](https://github.com/mauriceling/sipy/wiki/Data-Analysis---ttest) (Tests to compare means of 2 sets of observations)
      1. [variance](https://github.com/mauriceling/sipy/wiki/Data-Analysis---Variance-Test) (Tests for equality of variances)
   1. [[Platform Management]]: Commands to show and manage the behaviour of SiPy
   1. [[Plugin System]]: How to execute a plugin
1. [[SiPy Scripting]]
1. [[SiPy Kernel for Jupyter Notebook / JupyterLab]]
1. Development Guides
   1. [[How to Develop a Plugin]]
1. [[Wide Dataframe vs Long Dataframe]]
1. [[Releases]]
1. [Contributor's Code of Conduct](https://github.com/mauriceling/sipy/blob/main/CODE_OF_CONDUCT.md#contributor-covenant-code-of-conduct)
1. [[Developers and Contributors]]
1. [[Potential Future Development]]
<!-- 1. [Number of Downloads](https://hanadigital.github.io/grev/?user=mauriceling&repo=sipy)) -->

***
### References

**[5 | SiPy version 0.11.0 | SiPy Execution Log]** Ling, MHT. 2026. [SiPy Execution Logs as Reproducibility Infrastructure](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-Execution-Logs-as-Reproducibility-Infrastructure). American Journal of Pathology & Research 5(9): 1-3.
> Computational reproducibility requires more than retaining the final numerical results of an analysis. The computational environment, software versions, commands and execution sequence may all influence the results; therefore, form part of the computational record. Execution logs provide a straightforward mechanism for recording such information but conventional logs are generally passive records intended primarily for debugging or retrospective inspection. We describe an execution log framework implemented in SiPy, a lightweight statistical interface that coordinates external Python, R, Julia and shell scripts. The SiPy execution log records the SiPy version and release information, execution environment, interpreter versions, selected analytical Python packages, commands, results and timestamps. Five operations provide a complete execution record workflow: saving a log, reading a log, extracting its history, comparing the recorded environment with the current environment, and replaying the recorded commands to compare results. This transforms the execution log from a passive record into an executable provenance record that can be used to investigate reproducibility.

**[4 | SiPy version 0.9.0 | SiPy Kernel]** Ambel, W, Ling, MHT. 2026. [SiPy Kernel for Jupyter](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-Kernel-for-Jupyter). Medical - Clinical - Research 2(3):59-65.
> Jupyter Notebook and JupyterLab have become widely adopted platforms for interactive data analysis, teaching, and reproducible research. While many polyglot kernels enable multi-language execution through in-notebook language switching and in-memory data exchange; such approaches often blur language boundaries, resulting in increased coupling to kernel-specific abstractions, and complicate reproducibility outside the notebook environment. We present the SiPy kernel, a lightweight Jupyter kernel designed not as a multi-language interpreter but as a coordination interface for script-based scientific workflows. SiPy treats R, Julia, Python, and shell scripts as first-class external artefacts, executing them as standalone scripts rather than embedded notebook fragments. This design preserves explicit execution boundaries, enhances portability, and ensures that analytical components remain runnable outside Jupyter. The kernel integrates the SiPy interactive shell into Jupyter while maintaining minimal dependence on internal notebook APIs and avoiding interpreter embedding. Features include controlled execution with configurable timeouts, structured output capture, and support for HTML rendering within cells. By positioning Jupyter as a narrative and documentation layer rather than a computational substrate, the SiPy kernel offers an alternative architectural model for polyglot scientific computing that prioritizes transparency, reproducibility, and long-term maintainability over convenience-driven abstraction.

**[3 | SiPy version 0.8.0]** Ling, MHT. 2026. [SiPy 0.8.0 on the Three Legs of Python, R, and Julia](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-0.8.0-on-the-Three-Legs-of-Python%2C-R%2C-and-Julia). Acta Scientific Computer Sciences 8(1): 01-09.
> Python and R dominate contemporary scientific data analysis due to their mature ecosystems and extensive methodological support, yet performance limitations often arise in computation-intensive scenarios, leading to fragmented multi-language workflows. SiPy is a lightweight statistical interface written in Python that addresses this challenge by explicitly coordinating multiple languages while preserving clear execution boundaries. Building on earlier versions that integrated R as a statistical backend, this article reports SiPy 0.8.0 (released on 09 January 2026), which extends the framework to incorporate Julia as a high-performance computational engine and formalises script-level execution across Python, R, and Julia using a uniform subprocess-based model. In this three-legged architecture, Python functions both as the primary orchestration layer and as a scriptable computational backend, R provides rigorously validated statistical methods, and Julia supports performance-critical numerical computation and simulation. The system architecture underlying this design is described, including environment isolation, script-based execution, and conservative data exchange strategies that prioritise reproducibility and portability.

**[2 | SiPy version 0.7.0]** Ambel, W, Ling, MHT. 2026. [SiPy 0.7.0 – R-Based ANOVA and Survival Analyses](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-0.7.0-%E2%80%93-R-Based-ANOVA-and-Survival-Analyses). Open Access Journal of Science 9: 1-5.
> Statistics in Python (SiPy) is a data analysis tool built using Python and integrates analysis from R; yet, aiming to reduce the learning curve need to learn either Python or R. Recently, SiPy version 0.6.0 had been released but is lacking in ANOVA and survival analyses. Here, we extend SiPy version 0.6.0 to version 0.7.0 (codenamed Keropok), released on 05 December 2025, by integrating 8 ANOVA-based methods and 15 survival analysis methods from R.

**[1 | Primary reference for SiPy | SiPy version 0.6.0]** Tan, NTF, Mugundhan, M, Liu, T, Tan, RYH, Tang, AY, Sim, BJH, Tan, JZH, Ling, MHT. 2025. [SiPy – Bringing Python and R to the End-User in a Plugin-Extensible System](https://github.com/mauriceling/mauriceling.github.io/wiki/SiPy-%E2%80%93-Bringing-Python-and-R-to-the-End-User-in-a-Plugin-Extensible-System). Medicon Medical Sciences 8(6): 32-41.
> Data / statistical literacy is required for informed participation and better decision making in a literate society, and learning a data analysis tool may enhance the learning of statistical concepts. R and Python are well-known platforms for data analysis but are also difficult to learn even though they may be synergistic. Here, we present SiPy (Statistics in Python) as a data analysis tool built using Python and integrates analysis from R, and extensible using plug-ins. We will describe the architecture of the current version of SiPy, SiPy 0.6.0 codenamed “Otoro-Chutoro Continuum”, with a listing of the 60 available analytical functions across 8 function classes. This is followed by an elaboration of SiPy plugin system where end-users can add functions as plugins, before ending with a description of SiPy’s scripting system catering to modular scripting.
