# Continual learning benchmarks

A continual learning benchmark gives a learner tasks or data one after another and asks one or both of two things. Does it keep what it learned earlier? And does that make it better at what comes next?

This is a list of those benchmarks, from Split MNIST to streams of work for LLM agents, newest first in each section. Each one is described from its own paper or page.

[unify](https://unify.ai) keeps the list, last updated in December 2026. We do research on agents that learn from experience, and one of the benchmarks, Continual-ARC, is ours.

- [Agents that learn from experience](#agents-that-learn-from-experience)
- [Language models](#language-models)
- [Vision and language](#vision-and-language)
- [Images and video](#images-and-video)
- [Reinforcement learning, robots and driving](#reinforcement-learning-robots-and-driving)
- [Graphs, time series, sound and other data](#graphs-time-series-sound-and-other-data)

**Where to start.** For LLM agents, LifelongAgentBench, Continual Learning Bench, the Continual Learning Exam and Continual-ARC. For language models, TRACE. For images, Split CIFAR-100, CORe50 and CLEAR. For reinforcement learning, Continual World and COOM.

## Agents that learn from experience

- **[RUA-Arena](https://arxiv.org/abs/2612.37516)** (Dec 2026). Robot agents practice in simulation, are frozen, and are then tested on a new scene, object, rule, instruction or robot, and on all five at once. [Code](https://github.com/xwzhang221/RUA-Arena) [Site](https://xwzhang221.github.io/RUA-Arena/)
- **[RoboRSIBench](https://arxiv.org/abs/2612.25122)** (Dec 2026). 30 simulated robot manipulation tasks whose skills build on each other, in a kitchen, a laboratory and a supermarket. The agent practices on a budget, then takes an exam with what it learned frozen. [Site](https://scalelab-evolve.github.io/roborsibench.github.io)
- **[FDABench2](https://arxiv.org/abs/2612.16865)** (Dec 2026). 742 queries in 84 workloads over 15 enterprise data spaces. The queries share procedures, depend on knowing the data, or meet changes in it, so a data agent should get better at them as it works. [Code](https://github.com/fdabench/FDABench2)
- **[Robot Daily Exam](https://arxiv.org/abs/2612.15352)** (Dec 2026). An agent that controls a simulated robot works ten workdays in a row in each of six workplaces, such as a hospital and a supermarket. It can carry notes and control code from one day to the next. [Code](https://github.com/tapeo-ai/robot-daily-exam)
- **[DejaVuBench](https://arxiv.org/abs/2612.10884)** (Dec 2026). Six suites. Three are long streams of related tasks, in data analysis, operational ticketing and financial APIs, and the ticketing policies change midway. The other three test whether repeated attempts at one task help.
- **[Continual Orchestration Bench](https://arxiv.org/abs/2612.00604)** (Dec 2026). 128 requests in eight families of enterprise workflow. The agent should learn from similar earlier requests, and notice when a service's policies have changed. [Code](https://github.com/amazon-science/continual_orchestration_bench)
- **[No Reset](https://arxiv.org/abs/2611.41417)** (Nov 2026). GAIA2 and SWE-Bench Pro with up to 40 tasks solved in one session, compared with solving each task on its own. [Site](https://romainfrog.github.io/no-reset/)
- **[Context2Agent Bench](https://arxiv.org/abs/2611.40555)** (Nov 2026). A builder agent turns a company's messy records into a customer-support agent, then updates it over six stages of policy changes. 668 support tickets score the result. [Code](https://github.com/c2a-bench/c2a-bench)
- **[EvoSkill3D](https://arxiv.org/abs/2611.38648)** (Nov 2026). 1,000 tasks of rebuilding a 3D object or scene in code, to test whether the skills an agent picks up carry over to new tasks and combine. [Code](https://github.com/Fabulous1496/EvoSkill3D)
- **[EvoLink-Bench](https://arxiv.org/abs/2611.34400)** (Nov 2026). Long streams of tasks that build on each other, in office work, customer service dialogue, software and data engineering, and machine learning research. [Code](https://github.com/BUAA-Self-Evolving/EvoLink-Bench)
- **[RecurSciBench](https://arxiv.org/abs/2611.32508)** (Nov 2026). Agents improve themselves by analyzing or modeling scientific data, then take new modeling tasks, to show what carries over from one type of task, or one field, to another. [Site](https://www.scihorizon.cn/SelfEvolution)
- **[Continual-ARC](https://arxiv.org/abs/2611.14505)** (Nov 2026). A long stream of puzzles from the three ARC-AGI editions, in which tasks come back after gaps, each time with a new instance. Two tests follow, one on tasks the learner met and one on tasks it never met. Ours. [Code](https://github.com/unifyai/continual-arc) [Site](https://continual-arc.unify.ai)
- **[ReScopeBench](https://arxiv.org/abs/2611.05450)** (Nov 2026). Streams of tasks in 18 interactive environments that change without notice, to see which parts of its experience an agent revises, keeps or loses. [Code](https://github.com/JoeYing1019/ReScopeBench)
- **[Continual AutoResearch](https://arxiv.org/abs/2611.05108)** (Nov 2026). Nine families of machine learning problems, from symbolic regression to tabular AutoML. An agent that keeps its state is compared with a copy that is reset, on the same tasks, data and time.
- **[SelfImprove-Bench](https://arxiv.org/abs/2611.02797)** (Nov 2026). Six games, four of them generated from templates, to measure how far what an agent gained still holds as the tests move away from the games it trained on. [Code](https://github.com/theseus-labs-rsi/SelfImprove-Bench)
- **[CLR-Bench](https://arxiv.org/abs/2610.40758)** (Oct 2026). Each chain of tasks adds one hidden rule at a time. Cases the agent hasn't seen show whether it learned the rule or only listed its corrections. [Code](https://github.com/yausankit/clr-bench)
- **[Continual Learning Exam (CLE)](https://arxiv.org/abs/2610.33956)** (Oct 2026). 120 professional tasks written by experts, each a ladder of five levels. An agent has to pass one level to unlock the next, and later levels build on earlier ones. [Code](https://github.com/haoyu-zhao/Continual-Learning-Exam)
- **[Trace Evolution Bench](https://arxiv.org/abs/2610.15055)** (Oct 2026). Separates what an agent gains by updating itself from its own traces from the change that comes just from scoring it again. Three sets of 140 tasks, in coding, office work and manufacturing, with coding as the main one.
- **[EmbodiedCLBench](https://arxiv.org/abs/2610.13021)** (Oct 2026). Agents in an embodied simulation learn basic tasks first, then have to combine those skills in advanced tasks they haven't seen. [Code](https://github.com/PKU-VaLuE-Lab/EmbodiedCLBench)
- **[ScienceClaw-Eval](https://arxiv.org/abs/2610.08691)** (Oct 2026). Streams of scientific tasks in 23 disciplines, scored on correctness, on what the agent gains and keeps, and on transfer to other datasets. [Code](https://github.com/beita6969/ScienceClaw)
- **[Learn2Play Bench](https://arxiv.org/abs/2610.08215)** (Oct 2026). New text games whose rules are unfamiliar or counterintuitive, played over repeated attempts, with new instances to test what carries over. [Code](https://github.com/liushiliushi/Learn2Play-Bench)
- **[ServeLearnBench](https://arxiv.org/abs/2610.07792)** (Oct 2026). 7,718 tasks in retail support, banking and sales pitches. The policies are hidden and change over time, so the agent has to work them out from feedback. [Code](https://github.com/Infini-AI-Lab/ServeLearnBench)
- **[FrontierMemory](https://frontiermemory.com/blog/v1/)** (Oct 2026). One agent studies hundreds of earlier trajectories and writes a memory folder. A fresh agent then attempts 15 coding and knowledge-work tasks with that memory, and without it. [Code](https://github.com/letta-ai/frontiermemory)
- **[AhaBench](https://arxiv.org/abs/2609.05435)** (Sep 2026). Holds a later test fixed and changes the experience that comes before it, in mystery puzzles, computations taught by a person, and a business run for a simulated year.
- **[EvoHarnessBench](https://arxiv.org/abs/2609.04280)** (Sep 2026). An agent's tools, skills and specialist agents grow in stages over 802 tasks, to test whether it can still do what it could before. [Site](https://mas-orchestra.salesforceresearch.ai/evoharness/)
- **[FinEvo-Bench](https://arxiv.org/abs/2608.06144)** (Aug 2026). 120 open-ended financial tasks in 20 scenes. The six cases in each scene share one professional workflow, so earlier cases should help with later ones.
- **[PAST-Bench](https://arxiv.org/abs/2608.04003)** (Aug 2026). Personal agents work through ordered sequences of sessions, 204 episodes in 26 scenarios, with what they kept from earlier sessions switched on and off. [Code](https://github.com/Gen-Verse/PAST-Bench)
- **[ContinualSkillBench](https://arxiv.org/abs/2608.03874)** (Aug 2026). 500 tasks in five domains, ordered by difficulty and by what can carry over, for agents that build up a library of skills. [Code](https://github.com/gtynnn060110-hash/continual-skill-bench-final)
- **[PATH-Bench](https://arxiv.org/abs/2608.01149)** (Aug 2026). Sequences of coding and tool-use tasks in which the earlier tasks are chosen to help or to interfere with the later ones, to measure transfer and forgetting. [Code](https://github.com/Xidong-Yang/Pathbench)
- **[AgentStream](https://arxiv.org/abs/2608.00155)** (Aug 2026). Turns existing agent benchmarks into streams of tasks in three settings, isolated, sequential and interleaved, to compare self-evolving agents. [Code](https://github.com/Jasper-Yan/AgentStream)
- **[EvoAgentBench](https://arxiv.org/abs/2607.05202)** (Jul 2026). Tests whether abilities drawn from 528 training tasks help on 267 test tasks that need them, in web research, algorithms, software engineering and knowledge work. [Code](https://github.com/EverMind-AI/EvoAgentBench)
- **[FinEvolveBench](https://arxiv.org/abs/2606.06960)** (Jun 2026). Agents predict how 31 Chinese industry indices will move, from a stream of financial news and market data in the order it came, where feedback is noisy and experience is hard to reuse. [Code](https://github.com/DavidDeng01/FinEvolveBench)
- **[Continual Learning Bench (CL-Bench)](https://arxiv.org/abs/2606.05661)** (Jun 2026). Six domains, among them software engineering, disease outbreak forecasting and strategic games, whose tasks share a structure the system can discover as it goes. A gain metric separates what it learned from what it could already do. [Code](https://github.com/pgasawa/continual-learning-bench)
- **[AgentCL](https://arxiv.org/abs/2606.02461)** (Jun 2026). Compares streams whose later tasks are built to reuse earlier ones with ordinary streams, where nobody knows whether they can, in coding, deep research and language tasks. [Data](https://huggingface.co/datasets/osunlp/AgentCL)
- **[EvoMemBench](https://arxiv.org/abs/2605.18421)** (May 2026). 15 memory methods for agents, of five kinds, compared within one episode and from one episode to the next. [Code](https://github.com/DSAIL-Memory/EvoMemBench)
- **[SkillLearnBench](https://arxiv.org/abs/2604.20087)** (Apr 2026). 20 real-world tasks that depend on a skill, to compare methods that write an agent's skills from its experience. [Code](https://github.com/cxcscmu/SkillLearnBench)
- **[SkillFlow](https://arxiv.org/abs/2604.17308)** (Apr 2026). 166 tasks in 20 families. In each family the agent starts without skills, writes and repairs its own as it goes, and carries the library forward. [Code](https://github.com/ZhangZi-a/SkillFlow)
- **[SEA-Eval](https://arxiv.org/abs/2604.08988)** (Apr 2026). Short sequences that repeat a task, vary it or put unrelated ones in between, to see whether an agent needs fewer tokens as it gains experience, and not only whether it succeeds. [Site](https://leaperovo.github.io/SEA-Eval/)
- **[Trainee-Bench](https://arxiv.org/abs/2601.08173)** (Jan 2026). A trainee agent's first days in a new workplace. Tasks of different priorities stream in, and it should draw strategies from the ones it has done. [Code](https://github.com/KnowledgeXLab/EvoEnv)
- **[BELA](https://arxiv.org/abs/2511.22130)** (Nov 2025). An agent recommends products to one simulated customer after another, and should get better at finding out what they want. [Code](https://github.com/namkoong-lab/interactive-benchmark)
- **[Evo-Memory](https://arxiv.org/abs/2511.20857)** (Nov 2025). Ten datasets turned into streams of tasks, to compare memories that an agent updates after each one.
- **[MemoryBench](https://arxiv.org/abs/2510.17281)** (Oct 2025). Simulated user feedback over several domains, languages and types of task, to test whether a system learns from the feedback it gets in service. [Code](https://github.com/THUIR/MemoryBench)
- **[J-TTL](https://arxiv.org/abs/2510.13220)** (Oct 2025). An agent plays the same Jericho text game for several episodes in a row and tries to do better each time. [Code](https://github.com/yf-he/EvoTest)
- **[StuLife](https://arxiv.org/abs/2508.19005)** (Aug 2025). One term of a simulated student's life at college, from enrollment on, in three phases and ten scenarios. [Code](https://github.com/ECNU-ICALK/ELL-StuLife)
- **[SWE-Bench-CL](https://arxiv.org/abs/2507.00014)** (Jul 2025). 273 GitHub issues from SWE-bench Verified, in one sequence per repository ordered by difficulty and date, to test whether a coding agent builds on its experience or forgets it. [Code](https://github.com/thomasjoshi/agents-never-forget)
- **[EvaLearn](https://arxiv.org/abs/2506.02672)** (Jun 2025). 648 hard problems in 182 sequences, each of one type, solved in order so that earlier solutions can help with later ones. [Code](https://github.com/ByteDance-Seed/EvaLearn)
- **[LifelongAgentBench](https://arxiv.org/abs/2505.11942)** (May 2025). Interdependent tasks in a database, an operating system and a knowledge graph, each built on the skills it needs. [Code](https://github.com/caixd-220529/LifelongAgentBench)
- **[StreamBench](https://arxiv.org/abs/2406.08747)** (Jun 2024). A stream of inputs, each followed by feedback, on which an LLM agent should keep improving. [Code](https://github.com/stream-bench/stream-bench)

## Language models

- **[Continual Learning from a Year of News](https://arxiv.org/abs/2612.34737)** (Dec 2026). Models train in sequence on news from 2025 and answer 206,000 questions about it, to trace which facts they pick up and which they lose. [Data](https://huggingface.co/datasets/kyutai/CLKairosNewsQA)
- **[OAKS](https://arxiv.org/abs/2603.07392)** (Mar 2026). Facts that change several times over a stream of text, to test whether a model keeps track of them. [Code](https://github.com/kaistAI/OAKS)
- **[CurLL](https://arxiv.org/abs/2510.13008)** (Oct 2025). Skills in five stages, from ages five to ten, in 23.4 billion tokens of synthetic text, to measure forgetting and transfer as a language model learns them. [Code](https://github.com/tpavankalyan/CurLL-DataPipeline)
- **[CL²GEC](https://arxiv.org/abs/2509.13672)** (Sep 2025). Correcting the grammar of Chinese academic writing in one discipline after another, with 10,000 sentences from ten disciplines.
- **[TiC-LM](https://arxiv.org/abs/2504.02107)** (Apr 2025). Pretraining on 114 dumps of Common Crawl in time order, to see how well a model takes in new data and keeps what it knew. [Code](https://github.com/apple-aiml-research/ml-tic-lm)
- **[CITB](https://arxiv.org/abs/2310.14510)** (Oct 2023). Two long streams of tasks for continual instruction tuning, one of 19 dialogue tasks and one that adds 19 of other kinds. [Code](https://github.com/hyintell/CITB)
- **[TRACE](https://arxiv.org/abs/2310.06762)** (Oct 2023). Eight datasets learned in turn, covering domain knowledge, several languages, code and math, to measure what an aligned model forgets. [Code](https://github.com/BeyonderXX/TRACE)
- **[StreamingQA](https://arxiv.org/abs/2205.11388)** (May 2022). Questions on 14 years of dated news articles, with models tested every quarter as they read new ones. [Code](https://github.com/google-deepmind/streamingqa)
- **[TemporalWiki](https://arxiv.org/abs/2204.14211)** (Apr 2022). The changes between one snapshot of Wikipedia and Wikidata and the next, to test what a model updates and what it keeps. [Code](https://github.com/joeljang/temporalwiki)
- **[Continual Knowledge Learning (CKL)](https://arxiv.org/abs/2110.03215)** (Oct 2021). Measures three things in one model: world knowledge kept, outdated knowledge updated, and new knowledge learned. [Code](https://github.com/joeljang/continual-knowledge-learning)
- **[Firehose](https://arxiv.org/abs/2007.09335)** (Jul 2020). 100 million tweets by a million users over six years, for language models that adapt to each user as time passes. [Code](https://github.com/firehose-dataset/congrad)

## Vision and language

- **[CLeaRS](https://arxiv.org/abs/2604.00820)** (Apr 2026). Over 207,000 pairs of image and text from remote sensing, learned in sequence by task, by type of sensor, or through all ten subsets in a row. [Code](https://github.com/XingxingW/CLeaRS)
- **[CL-VISTA](https://arxiv.org/abs/2604.00677)** (Apr 2026). Eight video understanding tasks learned one after another by video language models, scored on performance, compute and memory. [Code](https://github.com/Ghy0501/MCITlib)
- **[MLLM-CTBench](https://arxiv.org/abs/2508.08275)** (Aug 2025). Seven tasks in six domains for instruction tuning a multimodal model in sequence, scoring its reasoning as well as its answers. [Code](https://github.com/yueluoshuangtian/MLLM-CTBench)
- **[MLLM-CL](https://arxiv.org/abs/2506.05453)** (Jun 2025). A multimodal model learns one new domain after another, or one new ability after another. [Code](https://github.com/bjzhb666/MLLM-CL)
- **[T2I-ConBench](https://arxiv.org/abs/2505.16875)** (May 2025). Teaching a text-to-image model new items and new domains in turn, and testing whether it can still draw what it could before. [Code](https://github.com/K1nght/T2I-ConBench)
- **[ViLCo-Bench](https://arxiv.org/abs/2406.13123)** (Jun 2024). A range of video and text tasks on ten-minute videos, learned in sequence. [Code](https://github.com/cruiseresearchgroup/ViLCo)
- **[CoIN](https://arxiv.org/abs/2403.08350)** (Mar 2024). Ten datasets in eight types of task, for instruction tuning a multimodal model in sequence. [Code](https://github.com/zackschen/CoIN)
- **[TiC-CLIP](https://arxiv.org/abs/2310.16226)** (Oct 2023). Timestamped image and text pairs for keeping CLIP models up to date. The largest set has 12.7 billion of them, from 2014 to 2022. [Code](https://github.com/apple-aiml-research/ml-tic-clip)
- **[CLiMB](https://arxiv.org/abs/2206.09059)** (Jun 2022). Vision-and-language tasks learned in sequence, and how quickly the model then learns new ones. [Code](https://github.com/GLAMOR-USC/CLiMB)

## Images and video

- **[LAPSE](https://arxiv.org/abs/2611.35750)** (Nov 2026). Recognizing places indoors from a four-legged robot's camera, as new scenes and lighting arrive in sequence.
- **[InCLAD](https://arxiv.org/abs/2610.15032)** (Oct 2026). Finding defects in industrial components, learned one component after another. [Code](https://github.com/LukaszMarcjan/InCLAD-benchmark)
- **[HERO](https://arxiv.org/abs/2607.08784)** (Jul 2026). Federated continual learning of image classes, in which many clients train one shared model, each from a stream of its own. It sets how much their data and their orders of tasks differ.
- **[Continual anomaly detection on the edge](https://arxiv.org/abs/2605.24251)** (May 2026). Finding defects in industrial products over separate tasks and under slow drift, made by distorting the images a little more each time, with speed measured on small devices. [Code](https://github.com/Continue-Edge-AI-Lab/Rethinking-Continual-AD)
- **[Continual medical image segmentation](https://arxiv.org/abs/2605.06160)** (May 2026). Outlining anatomy and tumors in medical scans as new hospitals, structures or organs arrive, scored on plasticity and cost as well as forgetting. [Code](https://github.com/DLwbm123/CL_Benchmark)
- **[Stage-Bench](https://arxiv.org/abs/2602.00573)** (Feb 2026). Classes whose members change form, such as a larva and its butterfly, learned one stage at a time in ten domains.
- **[LTLZinc](https://arxiv.org/abs/2507.17482)** (Jul 2025). Generates streams of image classes that follow a rule, such as a class that appears only once or some that keep coming back, to test whether knowing the rule helps a model remember. [Code](https://github.com/continual-nesy/LTLZinc)
- **[Continual-MEGA](https://arxiv.org/abs/2506.00956)** (Jun 2025). Finding defects and other anomalies as new kinds of object arrive, with a test on kinds the model never saw. [Code](https://github.com/Geonu-Lee/Continual-MEGA-Baseline)
- **[CMIP-CIL](https://arxiv.org/abs/2504.08422)** (Apr 2025). Recognizing 3D objects in point clouds after learning them from rendered images, as new classes arrive. [Code](https://github.com/chaoqi7/CMIP-CIL)
- **[CLDyB](https://arxiv.org/abs/2503.04655)** (Mar 2025). Searches for the tasks, and the order of tasks, that a given method finds hardest, for methods built on pretrained models.
- **[UnCLe](https://arxiv.org/abs/2410.18074)** (Oct 2024). Filling in depth maps without labels, over a sequence of datasets with different scenes and sensors.
- **[PoseAdapt](https://arxiv.org/abs/2409.20469)** (Sep 2024). Estimating human poses as photographs get more crowded, get darker, or are turned into grayscale and depth maps, without access to earlier data. [Code](https://github.com/dfki-av/poseadapt)
- **[TiROD](https://arxiv.org/abs/2409.16215)** (Sep 2024). Detecting objects in video from a small mobile robot, across several domains and classes. [Code](https://github.com/pastifra/TiROD_code)
- **[OpenCIL](https://arxiv.org/abs/2407.06045)** (Jul 2024). Learning new classes while still noticing images that belong to none of them. [Code](https://github.com/mala-lab/OpenCIL)
- **[CLoG](https://arxiv.org/abs/2406.04584)** (Jun 2024). Continual learning for models that generate images, rather than classify them. [Code](https://github.com/linhaowei1/CLoG)
- **[Multi-label chest X-rays](https://arxiv.org/abs/2404.06859)** (Apr 2024). Seven tasks and nineteen classes from two hospitals' chest X-rays, in which some tasks bring new classes and others bring known ones from the other hospital.
- **[PointCLIMB](https://arxiv.org/abs/2304.06775)** (Apr 2023). New classes of 3D object learned from point clouds, without keeping old examples.
- **[Wild-Time](https://arxiv.org/abs/2211.14238)** (Nov 2022). Five datasets that really shift over time, from patient prognosis to news classification. [Code](https://github.com/huaxiuyao/Wild-Time)
- **[NEVIS'22](https://arxiv.org/abs/2211.11747)** (Nov 2022). A stream of over 100 image classification tasks from 30 years of computer vision papers, in the order they appeared. [Code](https://github.com/google-deepmind/dm_nevis)
- **[CLAD](https://arxiv.org/abs/2210.03482)** (Oct 2022). Classifying and detecting objects for autonomous driving, with a classification stream in the order the data was recorded. [Code](https://github.com/VerwimpEli/CLAD)
- **[CDDB](https://arxiv.org/abs/2205.05467)** (May 2022). Detecting deepfakes as new kinds of them keep appearing. [Code](https://github.com/Coral79/CDDB)
- **[LifeLonger](https://arxiv.org/abs/2204.05737)** (Apr 2022). Classifying diseases in medical images as new tasks, new classes and whole new datasets arrive. [Code](https://github.com/mmderakhshani/LifeLonger)
- **[Split ImageNet-R](https://arxiv.org/abs/2204.04799)** (Apr 2022). The 200 classes of ImageNet-R in ten tasks of 20 classes each. Introduced with DualPrompt. [Code](https://github.com/google-research/l2p)
- **[vCLIMB](https://arxiv.org/abs/2201.09381)** (Jan 2022). New classes of human action learned from video, with the same number of classes in every task. [Code](https://github.com/ojedaf/vCLIMB_Benchmark)
- **[CLEAR](https://arxiv.org/abs/2201.06289)** (Jan 2022). Photos from 2004 to 2014, whose subjects change naturally over the decade. [Site](https://clear-benchmark.github.io)
- **[CLOC](https://arxiv.org/abs/2108.09020)** (Aug 2021). 39 million photos taken over nine years, learned as one stream. The task is to tell where each was taken.
- **[CTrL](https://arxiv.org/abs/2012.12631)** (Dec 2020). Streams of tasks built to test transfer and how a method scales with the number of tasks, not only forgetting. [Code](https://github.com/facebookresearch/CTrLBenchmark)
- **[Stream-51](https://openaccess.thecvf.com/content_CVPRW_2020/html/w15/Roady_Stream-51_Streaming_Classification_and_Novelty_Detection_From_Videos_CVPRW_2020_paper.html)** (Jun 2020). Objects learned from video as it streams in, with new kinds of object the model should recognize as new. [Code](https://github.com/tyler-hayes/Stream-51)
- **[Continual few-shot learning](https://arxiv.org/abs/2004.11967)** (Apr 2020). One few-shot task after another, then a test on all of them. [Code](https://github.com/AntreasAntoniou/FewShotContinualLearning)
- **[OpenLORIS-Object](https://arxiv.org/abs/1911.06487)** (Nov 2019). Object recognition from a robot's cameras, under the changing conditions a robot meets. [Code](https://github.com/lifelong-robotic-vision/OpenLORIS-Object)
- **[CORe50](https://arxiv.org/abs/1705.03550)** (May 2017). 50 household objects filmed in 11 sessions, with different backgrounds and lighting. [Code](https://github.com/vlomonaco/core50) [Site](https://vlomonaco.github.io/core50/)
- **[Split CIFAR-100](https://arxiv.org/abs/1703.04200)** (Mar 2017). The classes of CIFAR-100, a few per task. The version in this paper starts with the whole of CIFAR-10.
- **[Split MNIST](https://arxiv.org/abs/1703.04200)** (Mar 2017). The ten digits in five tasks of two digits each.
- **[Permuted MNIST](https://arxiv.org/abs/1312.6211)** (Dec 2013). The same digits in every task, with their pixels rearranged in a different fixed order each time. [Code](https://github.com/goodfeli/forgetting)

## Reinforcement learning, robots and driving

- **[CURB](https://arxiv.org/abs/2612.34413)** (Dec 2026). Forecasting how vehicles move at eleven locations learned one after another, with every earlier location tested again.
- **[ContinualDrive](https://arxiv.org/abs/2611.32529)** (Nov 2026). A deployed driving planner is updated on real driving logs, one group of scenarios at a time, and judged against the version already deployed. [Code](https://github.com/continualdrive/benchmark)
- **[LiSoNav-Eval](https://arxiv.org/abs/2610.10125)** (Oct 2026). Finding one small object after another in the same simulated home, some of them moved since the agent last saw them. [Code](https://github.com/hhhhhjg/LiSoNav-Benchmark)
- **[Language-perturbed LIBERO](https://arxiv.org/abs/2610.00542)** (Oct 2026). LIBERO with its instructions reworded or their meaning changed, to check that a robot that kept its skills still follows the words. [Site](https://sites.google.com/view/stillgrounded)
- **[Compositional Continual Learning](https://arxiv.org/abs/2609.22055)** (Sep 2026). Robot manipulation tasks that combine parts of the tasks before them, to isolate what a world model reuses. [Code](https://github.com/object814/Compositional-Continual-Learning-Benchmark) [Site](https://object814.github.io/Compositional-Continual-Learning/)
- **[EvoNav-Bench](https://arxiv.org/abs/2609.08292)** (Sep 2026). An agent looks for one target after another in a simulated home that changes between tasks, so what it saw before helps but can be out of date.
- **[CRoSS](https://arxiv.org/abs/2602.04868)** (Feb 2026). A wheeled robot and a robotic arm in a realistic simulator, with a large number of tasks to learn in sequence. [Code](https://github.com/anon-scientist/continual-robotic-simulation-suite)
- **[MEAL](https://arxiv.org/abs/2506.14990)** (Jun 2025). Agents that have to cooperate, over sequences of 100 tasks that train in a few hours on one GPU. [Code](https://github.com/TTomilin/MEAL)
- **[Continual NavBench](https://arxiv.org/abs/2506.02883)** (Jun 2025). Finding the way through one video-game maze after another, learned offline from ten hours of people playing them. [Code](https://github.com/anthony-kobanda/continual-nav-bench) [Site](https://sites.google.com/view/continual-nav-bench)
- **[AgarCL](https://arxiv.org/abs/2505.18347)** (May 2025). The game Agar.io, which never resets, so the agent has to keep learning. [Code](https://github.com/machado-research/AgarCL)
- **[GOAT-Bench](https://arxiv.org/abs/2404.06609)** (Apr 2024). In a simulated building, an agent goes to one target after another, each given as a category, a description or a picture, to test how much its memory of the place helps. [Code](https://github.com/Ram81/goat-bench)
- **[COOM](https://neurips.cc/virtual/2023/poster/73450)** (Dec 2023). Sequences of tasks in Doom, played from first-person images. [Code](https://github.com/TTomilin/COOM)
- **[LIBERO](https://arxiv.org/abs/2306.03310)** (Jun 2023). 130 robot manipulation tasks in four suites, with human demonstrations for all of them, to study which knowledge transfers. [Code](https://github.com/Lifelong-Robot-Learning/LIBERO)
- **[CORA](https://arxiv.org/abs/2110.10067)** (Oct 2021). Atari, Procgen, NetHack and chores in a home simulator, for measuring forgetting, plasticity and generalization. [Code](https://github.com/AGI-Labs/continual_rl)
- **[Continual World](https://arxiv.org/abs/2105.10919)** (May 2021). Sequences of robot tasks built on Meta-World, with forward transfer as the central goal, rather than forgetting alone. [Code](https://github.com/awarelab/continual_world)
- **[Lifelong Hanabi](https://arxiv.org/abs/2103.03216)** (Mar 2021). The cooperative card game Hanabi, learned with one partner after another. [Code](https://github.com/chandar-lab/Lifelong-Hanabi)
- **[Jelly Bean World](https://arxiv.org/abs/2002.06306)** (Feb 2020). An infinite two-dimensional grid world for agents that never stop learning. [Code](https://github.com/eaplatanios/jelly-bean-world)

## Graphs, time series, sound and other data

- **[Continual knowledge tracing](https://arxiv.org/abs/2612.14457)** (Dec 2026). Predicting whether students will answer exercises correctly, as an online learning platform keeps adding new ones.
- **[KuaiRecV2](https://arxiv.org/abs/2611.16795)** (Nov 2026). Video recommendation on Kuaishou's data, with 30 days of interactions and a changing pool of videos. [Code](https://github.com/cxli2333/KuaiRecV2)
- **[Continual anomaly detection in tables](https://arxiv.org/abs/2607.18289)** (Jul 2026). Five sets of tasks, each in six orders, made from three cybersecurity datasets, for spotting anomalies as the data shifts. [Code](https://github.com/lifelonglab/CAD-Benchmarks-Framework)
- **[DRIFT](https://arxiv.org/abs/2605.12998)** (May 2026). Learning on graphs whose data shifts continuously, with no marked boundaries between tasks. [Code](https://github.com/UConn-DSIS/DRIFT)
- **[PrimeKG-CL](https://arxiv.org/abs/2605.10529)** (May 2026). A biomedical knowledge graph as it stood in June 2021 and in July 2023, with what was added and removed in between. [Code](https://github.com/yradwan147/primekg-cl-neurips2026)
- **[EHRTransferBenchmark](https://arxiv.org/abs/2605.03832)** (May 2026). A model trained on one hospital's intensive care records is trained again on those from one of four regions of the United States, then tested on both. [Code](https://github.com/kingrc15/EHRTransferBenchmark)
- **[Continual audio-visual segmentation](https://arxiv.org/abs/2603.08967)** (Mar 2026). Outlining the objects that make the sound in a video, learned under four protocols without keeping old examples. [Code](https://gitlab.com/viper-purdue/atlas)
- **[CoPeP](https://arxiv.org/abs/2603.00253)** (Mar 2026). Pretraining a protein language model on ten yearly releases of a protein database, as entries are added and taken out, scored on 31 tasks. [Code](https://github.com/chandar-lab/CoPeP)
- **[Continual learning for engineering design](https://arxiv.org/abs/2504.12503)** (Apr 2025). Predicting the drag of ships, cars and gliders from their shape, in nine benchmarks made from five datasets. Designs arrive by range of drag or, in two of the nine, by type of car. [Code](https://github.com/kmsamuel/cl-for-engineering-release)
- **[MetaCLBench](https://arxiv.org/abs/2504.00174)** (Apr 2025). Learning new classes of images and sounds from few examples on small devices, scored on accuracy, memory, speed and energy.
- **[EVDA](https://arxiv.org/abs/2405.08596)** (May 2024). Detecting faked speech in eight datasets learned one after another, which differ in language, Chinese or English, and in recording conditions. [Code](https://github.com/Cecile-hi/Evolving-FAD-CL-Benchmark)
- **[TSCIL](https://arxiv.org/abs/2402.12035)** (Feb 2024). New classes of human activity and hand gesture, learned in sequence from motion and muscle sensors. [Code](https://github.com/zqiao11/TSCIL)
- **[CGLB](https://proceedings.neurips.cc/paper_files/paper/2022/hash/548a41b9cac6f50dccf7e63e9e1b1b9b-Abstract-Datasets_and_Benchmarks.html)** (Nov 2022). Node-level and graph-level tasks, for learning on graphs as new ones arrive. [Code](https://github.com/QueuQ/CGLB)

## What isn't here

Benchmarks of whether an agent can recall facts from long conversations, such as [LoCoMo](https://arxiv.org/abs/2402.17753) and [LongMemEval](https://arxiv.org/abs/2410.10813). Recalling a fact isn't the same as getting better at a task.

Continual Learning Bench is called CL-Bench for short, but so is [another benchmark](https://arxiv.org/abs/2602.03587), which tests whether a model can learn from the context it is given, not from one task to the next.

## Adding one

Open an issue or a pull request with a link to the paper. A benchmark belongs here if it measures what a learner gains or loses from the tasks or data that came before.

## License

The list is in the public domain ([CC0 1.0](LICENSE)).
