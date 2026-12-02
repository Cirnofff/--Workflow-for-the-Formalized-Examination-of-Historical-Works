# -Workflow-for-the-Formalized-Examination-of-Historical-Works
这是一份可以供LLM使用的对历史学文本进行形式化验证的工作流程。在配置了需要的环境后，将其直接提供给LLM，并附上要处理的历史学专著/论文，即可开始对其进行拆解和形式化验证。已知ChatGPT-6.2 Astra 和Gemini 4 Carbon 可以正常使用，其他LLM尚未测试。（The English version of readme follows the Simplified Chinese version.）

环境依赖：Python 3.14.8(未在其他版本测试)，Isabelle2026。

本工作流程是为了解决什么问题：
                           1.减轻面对大量文本时的阅读压力来为更有价值的阅读节约时间。通过提取一份历史学专业文本中的论证依据、结论和主要论证链条，并将其集中展现，读者可以清晰地看到作者”用了什么，想说明什么”。
                           2.对历史学文本进行形式化验证。将文本中可能存在的逻辑错误和隐藏前提展现出来，使得读者可以批量地发现问题。
                           3.为LLM进一步介入历史学研究做准备。本工作流程目前仅限于一篇文章内，将来会扩展到对引用材料的核查与文章对读，以使LLM能够全流程为历史学研究提供辅助。

本工作流程的产出：
                 这套工作流程生成一份可按核心论证浏览的全书检验报告，并保留逐章阅读笔记、可定位的原文摘录、论证链、共享术语表、Isabelle/HOL 理论文件和运行回执。读者可以从作者的一项判断出发，查看它用了哪些材料和前提、在这些条件下能否成立，以及反模型还容许哪些解释。全书依赖图则显示，撤去一项材料或预设后，哪些结论会失去支持，哪些仍有其他论证路线。尚未完成或求解未决的项目会在报告中标明。
                 核心产出及其阅读说明：
                        打开 发布/论证诊断与悬置浏览.html 即可浏览全书。主页面顶部有三个标签，可以从一项具体判断读起，也可以先看贯穿各章的论证脉络。
                        - 逐单元论证体检。左栏可按篇章、关键词或检验结果查找论证。选中一项后，右栏先列出作者要成立的判断，再逐条展示这一步用了哪些前提、要推出什么，以及 Isabelle 得到了什么结果。展开原文依据可以核对上下文。遇到反模型时，可在“结果释义”中看到哪些理由依然成立、结论为什么仍可能落空。切换到“全部前提命题”，还能反查一项前提用在了哪些地方。
                        - 核心度排序与悬置连带影响。这里可以查看哪些材料和预设支撑了较多结论，哪些判断又被后文反复用作理由。在模拟器中选中一项或多项依据，暂时撤去其支持，即可看到哪些结论随之失去支持，哪些仍有其他路线可以成立。
                        - 跨章论证脉络总览。按贯穿全书的问题汇集相关章节，先写明作者最终要成立的判断，再列出通往这一判断的各项论证。点击编号即可回到相应单元，核对其中一步。
                        页面顶部还提供三个核查入口。原文与记录全账本用于对读原段、主张、重建步骤和运行回执。静态依赖表集中列出各项依据与结论之间的关系。共享词表解释公式中的符号分别指什么对象、时期或历史概念。
                        里面的符号H通常代表LLM补充的隐藏前提。

本工作流程的基本设计理念：
                    1.一切论述都可以拆成命题与结论。
                    2.知识本身由auctoritas（如西塞罗的论述“haec ergo argumentatio, quae dicitur artis expers, in testimonio posita est.Testimonium autem nunc dicimus omne quod ab aliwua re externa sumitur ad faciendam fidem.Persona autem non qualiscumque est testimoni pondus habet; ad fidem enim faciendam auctoritas quaeritur;sed auctoritatem aut natura aut tempus affert”主要负责处理testimonium，是一种外部的，非ratio的力量，是一种使人服从和使人相信的力量，我这样表述的意思是说，他无法为命题的真值提供任何推理意义上的保障，所以是非ratio的。它的词源auctor曾经被用来指代历史学作家（例如修昔底德）和法律层面的发起者（法官，立法者，证人）。因为没有权威，那么理性所需的基本真命题会被完全限制在自身的直接经验中。auctoritas为testimonium提供效力，testimonium为ratio提供材料，最后产出知识。）和ratio（强调对语义和逻辑关系的考察，主要负责处理命题之间的蕴含关系，融贯性一致性等问题。）的相互作用构成。接受权威的过程中需要有理性的参与，需要考察权威提供的命题与既有知识之间的连贯性，同时也需要考察不同命题之间是否产生冲突，找出是哪方面出了问题，如果找不出，就需要暂时悬置。
                    3.设想这样一种可能，即把在一个论证中的auctoritas和ratio之间的关系结构的考察带回到这里的auctoritas之中去，在那个auctoritas中也展开这样的结构，直至回推至某个形而上的，不可继续向前解释的起点。在一篇历史学的著作中，去清晰地看到一篇文章的结构，哪里是真正有效的部分，哪里的auctoritas可以置疑，哪里存在ratio的漏洞。以至于，甚至是参与auctoritas的建构中，参与到历史学的考证中。让历史系的研究能够成为人工智能深度参与的东西。
                    4.暂时搁置对auctoritas的考察，仅考察在接受作者给出的命题的情况下对ratio进行检验，以检查其论证的过程是否正确，有无逻辑问题，在接受这样的结论的情况下还要接受哪些前提，会不会推导出与前提的矛盾，会不会导致模态坍缩，有没有外延与内涵的混淆，有没有隐藏前提，推理强度不对应等问题。
                    5.技术设想。用llm模型将作者文本转化为基本论证结构，确定命题与结论，确定词表，决定不同的表述能否写成一个谓词，两个概念是有区别还是没区别，并将其转译Isabelle/HOL能够处理的代码，进行形式化验证。nitpick自动反例查找，Sledgehammer自动证明锤把前提和作者声称的结论扔进去，自动调用外部求解器搜索推导链，区分内涵 γ”与“外延 δ”及刚性化算子 ↓，锁定有效推理链和最小化前提集，标记逻辑滑坡和谬误，补写可能的隐藏前提（价值依据/隐性公理）并标记，组装全书认识论依赖图，以便于发现悬置某一前提或结论会导致多少后续论证悬置。llm设计SSE（浅层语义嵌入），使得Isabelle/HOL能够处理历史学文本。

 本工作流程的局限： 
                 1.它目前仍是一个很原始的、欠完善的测试版。
                 2.LLM面对历史学专业文本的局限：LLM并不能很好地处理历史学文本。在提取论证链和谓词确定时及转译过程中，LLM常表现出两种倾向：为作者打圆场，用结论去写命题，使论述一定能通过形式化验证；抑或者机械地切碎文本，缺少必要的谓词对齐，使得完全无法通过验证。本工作流程已尽力克服这一点，但仍不完美。
                 3.已有逻辑求解器的专业局限：本流程使用的Isabelle并非专门为历史学设计的，本工作流程采用SSE（浅层语义嵌入）方式使得逻辑求解器可以处理历史学内容，但这可能淹没历史学本身特有的内部逻辑（参考《historians fallacies toward a logic of historical thought》by David Hackett Fischer）。
                 4.个人能力问题：我是baka。既不敢说自己懂历史学，也不敢说自己懂逻辑学，更不敢说自己懂计算机科学。因此，这本质上是“baka的灵机一动”。

本工作流程的参考文献：
                      1.Christoph Benzmüller and David Fuenmayor, “Computer-Supported Analysis of Positive Properties, Ultrafilters and Modal Collapse in Variants of Gödel’s Ontological Argument,” Bulletin of the Section of Logic, vol. 49, no. 2 (June 2020), pp. 127–148.
                      2.David Hackett Fischer, Historians’ Fallacies: Toward a Logic of Historical Thought, New York: Harper Perennial, 1970.
                      3.西塞罗著，王晓朝译：《西塞罗全集》修辞学卷，北京：人民出版社，2007年。

The English version of this README follows the Simplified Chinese version.

This workflow lets a large language model (LLM) reconstruct and formally verify arguments in historical scholarship. Once you have set up the required environment, give the LLM the workflow together with the historical monograph or article you want to examine. The model can then begin identifying the author’s arguments and testing them. The workflow has been tested with ChatGPT-6.2 Astra and Gemini 4 Carbon. Other models have yet to be tested.

Environment requirements. Python 3.14.8 and Isabelle2026. Other versions of Python have yet to be tested.      

What problems is this workflow meant to solve?
1. Ease the burden of reading large amounts of material and save time for closer reading. The workflow brings together the evidence, conclusions, and main lines of argument in a work of historical scholarship. The reader can see what the author draws on and what they are trying to establish.
2. Formally test arguments in historical writing. The workflow brings possible logical errors and unstated premises into view, so readers can identify problems across many arguments in a single work.
3. Prepare for broader use of LLMs in historical research. The current workflow examines one work at a time. I intend to extend it to checking cited sources and reading works alongside one another, so that LLMs can assist throughout the research process.

Workflow outputs
The workflow produces a verification report organized around the work’s core arguments. It also preserves chapter-by-chapter reading notes, source excerpts with precise locations, reconstructed chains of reasoning, a shared glossary, Isabelle/HOL theory files, and records of the verification runs.

Readers can start with a claim and trace the evidence and premises the author uses to support it. The report shows whether the claim follows under those conditions and, where a countermodel is found, how the premises can hold while the conclusion fails. A dependency graph shows which conclusions lose support when a piece of evidence or an assumption is withdrawn, and which retain an alternative line of support. The report marks incomplete checks and cases where the solver reached no decision.

How to read the main report
Open 发布/论证诊断与悬置浏览.html to browse the report. The three tabs at the top let you start with an individual claim or follow a line of reasoning across chapters.
- Argument checks by unit (逐单元论证体检). Use the left panel to find an argument by chapter, keyword, or verification result. Select a unit to see the claim the author wants to establish. The right panel shows the premises used at each step, the intended conclusion, and Isabelle’s result. Expand the source evidence to read the passage in context. When a countermodel is available, Interpretation of results (结果释义) explains which premises still hold and how the conclusion can nevertheless fail. Select All premises (全部前提命题) to trace a premise to every argument that uses it.
- Dependency rankings and the effects of withdrawing assumptions (核心度排序与悬置连带影响). This tab shows which pieces of evidence and assumptions support the most conclusions, as well as which claims later arguments repeatedly use as premises. In the simulator, select one or more items to withdraw their support temporarily. You can then see which conclusions lose support and which still follow by another route.
- Arguments across chapters (跨章论证脉络总览). This tab groups related passages around questions that run through the book. Each entry states the judgment the author ultimately wants to establish and lists the arguments leading to it. Select an argument ID to inspect that step in detail.
Three further resources are available at the top of the page. Source text and full records (原文与记录全账本) places original passages alongside the corresponding claims, reconstructed steps, and verification records. The static dependency table (静态依赖表) lists the relationships between premises and conclusions. The shared glossary (共享词表) identifies the entities, periods, and historical concepts represented by the symbols in the formulas.

The symbol H usually denotes a possible unstated premise proposed by the LLM.

Design principles
1. Any argument can be broken down into premises and conclusions.
2. Knowledge arises from the interaction of auctoritas and ratio. Cicero writes on the role of testimony:
haec ergo argumentatio, quae dicitur artis expers, in testimonio posita est.Testimonium autem nunc dicimus omne quod ab aliwua re externa sumitur ad faciendam fidem.Persona autem non qualiscumque est testimoni pondus habet; ad fidem enim faciendam auctoritas quaeritur;sed auctoritatem aut natura aut tempus affert

As I use the term here, auctoritas gives weight to testimonium, or testimony. It is an external force that can command assent and inspire belief. I distinguish it from ratio because the authority of a source cannot, by itself, guarantee the truth of a proposition by inference. The Latin word auctor, from which auctoritas derives, could refer to a historical writer such as Thucydides or to someone whose intervention carries weight in law, such as a judge, legislator, or witness. Without auctoritas, the basic truths available to our reasoning would be confined to our own direct experience. Auctoritas lends weight to testimonium, testimonium supplies ratio with material, and knowledge emerges from their interaction.

Ratio examines meanings and logical relations. It asks whether one proposition entails another, whether claims form a coherent account, and whether they are mutually consistent. Accepting an authority itself calls for reasoning. We need to examine how a claim received on authority fits with what we already know, whether it conflicts with other claims, and where the source of any conflict lies. If we cannot identify the source of the difficulty, we should suspend judgment.
3. The same inquiry can be applied to the authority behind a premise. Suppose we have traced the relationship between auctoritas and ratio within an argument. We might then turn to a source that serves as an authority in that argument and examine the interplay of authority and reasoning within the source itself. In principle, we could continue tracing the chain back to a metaphysical starting point that admits of no further explanation. For historical scholarship, the immediate aim is to see how a work is put together, where its reasoning holds, where its authorities can be questioned, and where gaps in inference remain. A longer-term possibility is for AI to participate in the critical examination of historical evidence through which sources acquire their authority.
4. The current workflow provisionally accepts the author’s source claims and examines the reasoning built on them. Given the propositions the author asks us to accept, do the steps of the argument hold? What further assumptions would we need to accept the conclusion on the author’s grounds? Does adding the conclusion create a contradiction with the premises? Other questions include whether the argument leads to modal collapse, confuses intension with extension, relies on an unstated premise, or draws a stronger conclusion than its premises warrant.
5. The LLM reconstructs the argument and designs a shallow semantic embedding for Isabelle/HOL. It identifies premises and conclusions, builds a shared vocabulary, and decides when two expressions can share a predicate and when a conceptual distinction requires separate predicates. It then translates the argument into Isabelle/HOL. The formalization distinguishes intensions (γ) from extensions (δ) and can use a rigidification operator (↓) to hold a reference fixed.
   Sledgehammer takes the premises and the author’s stated conclusion and calls external provers to search for a proof. Nitpick searches for a countermodel. The workflow uses the results to identify valid chains of reasoning, test whether smaller sets of premises suffice, and flag possible inferential gaps or fallacies. The LLM can also propose and label possible unstated premises, including value judgments and implicit axioms. Finally, the workflow assembles a dependency graph for the whole work, allowing readers to trace how many later arguments would lose support if a particular premise or conclusion were suspended.

Limitations
1. This is an early beta. The workflow is still rudimentary and has room for improvement.
2. LLMs struggle with specialist historical writing. When reconstructing an argument, choosing predicates, and translating prose into formulas, a model tends toward one of two extremes. It may give the author too much help, building the desired conclusion into the premises so that the argument is bound to pass verification. Or it may break the text into isolated fragments and fail to recognize when different passages need the same predicate. In that case, even a sound inference can become impossible to recover. I have tried to address both tendencies, with only partial success.
3. Existing proof tools have disciplinary limits. Isabelle was not designed specifically for historical research. This workflow uses a shallow semantic embedding (SSE) to express historical claims in a form Isabelle can handle. In doing so, it risks obscuring forms of reasoning distinctive to historical inquiry. See David Hackett Fischer’s Historians’ Fallacies: Toward a Logic of Historical Thought.
4. My own limitations matter too. I’m a baka (a fool). I wouldn’t claim expertise in history or logic, much less computer science. This is, essentially, a baka’s bright idea.

References for This Workflow
1. Christoph Benzmüller and David Fuenmayor, “Computer-Supported Analysis of Positive Properties, Ultrafilters and Modal Collapse in Variants of Gödel’s Ontological Argument,” Bulletin of the Section of Logic, vol. 49, no. 2 (June 2020), pp. 127–148.
2. David Hackett Fischer, Historians’ Fallacies: Toward a Logic of Historical Thought (New York: Harper Perennial, 1970).
3. Marcus Tullius Cicero, The Complete Works of Cicero, volume on rhetoric, translated into Chinese by Wang Xiaochao (Beijing: People’s Publishing House, 2007).
