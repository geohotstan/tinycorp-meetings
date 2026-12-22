# 2026-12-21 Meeting

### Meeting Agenda

**Time:** new meeting #50, 12/21 9am Monday San Diego time

### Audio

[Youtube Link](https://www.youtube.com/watch?v=71YH_FIg4Pk)

### Highlights

- **[Company Update](#geohot-000018)**: Computer sales are strong but builds are taking longer than expected. 45% of MI300s have been tested, with many not working. Batch 2 is $89,000 with four MI300Xs, batch 3 will cost more, and the first batch should ship in Q1.
- **[Programming Languages in the LLM Era](#geohot-000331)**: Languages will still matter for concisely specifying what you want and how to implement it, with formally verifiable languages worth studying.
- **[UIR GEMM Performance](#qazalin-000548)**: The UIR version of the fastest RDNA 3 float32 GEMM uses the same strategy as the assembly version but is still 30% slower because of how it is lowered.
- **[UIR JIT Export](#geohot-001212)**: The JIT should export safetensors files with lowered UIR in the metadata, possibly with an option to reference existing weights instead of re-saving them.
- **[Fast LLM Inference Engine](#geohot-001648)**: Move models into slop kernels with precompiled prefill and decode JITs. Targets are a 2-second `llm.py` startup, or at least under 5 seconds, with state-of-the-art performance.
- **[Formal Verification](#geohot-002050)**: The goal is to check whether two UIRs, such as a spec and a decode JIT, are equivalent, strongly enough to withstand LLM red-teaming. Chenyu will lead the investigation.
- **[Data Race Verification](#geohot-002730)**: Proving the absence of data races is very hard, especially write-write races on global buffers. In studentgrad, the approach is to design the language so races can't be written.
- **[Proofs via Rewrites](#sieds-lykles-003544)**: An alternative is to transform the spec into the implementation using proven-correct rewrites, with an LLM or search generating the proof.
- **[Hardware and Small Dtypes](#geohot-003801)**: One working FPGA card is available for the PCIe resetter effort. FP4-only matrix multiplication was raised as a potential advantage for a custom chip.
- **[Bare-Metal GPU Boot](#nimlgen-004316)**: The C code generation works but needs refactoring. A full exported JIT ran Kimi on tiny-s3 without Linux, with GPU kernels talking directly to the network card.
- **[VM Networking and Cleanup](#chrism-004712)**: VMs are getting Mellanox virtual functions for RoCE networking. VMs alive for more than 7 days can now be deleted without asking.
- **[CI and Benchmarks](#geohot-005309)**: Remove the separate `update_benchmark` flow and run everything in VMs on every PR. This requires faster BEAM and possibly slimmer multi-GPU benchmarks.
- **[Tinybox Shipping](#wozeparrot-005836)**: Provisioning is progressing and many tinyboxes are now shipping.
- **[MAP and Year-End Wrap-Up](#geohot-010142)**: `UNSHARD` is effectively `MAP`, and Geohot plans to get `MAP` into tinygrad this week, handled in rangeify as in studentgrad.

### Transcript
##### **Chenyu** [[00:00:00](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=0)]
I didn't set an agenda today. I don't know if we have an agenda. But welcome, everyone, to our Monday meeting, Christmas edition. We can start with company updates.

##### **Geohot** [[00:00:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=18)]
We've been selling a lot of computers. Definitely have no shortage of computer sales, so that's good. We're working on getting the computers built, which is taking longer than expected, which is less good.

##### **Geohot** [[00:00:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=40)]
We have a lot of MI300s, which is good. A lot of them don't work, which is not good. Making a lot of progress on going through them all.

##### **Geohot** [[00:01:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=61)]
I guess I won't reveal the total number. We've tested 45% of them now. And yeah, I really want to push to get your computers made.

##### **Geohot** [[00:01:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=76)]
Also, if you haven't bought a computer, buy before batch 2 runs out, because batch 3 is going to cost even more. They're $89,000, and they're four MI300Xs.

##### **Chenyu** [[00:01:37](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=97)]
When do we expect the first batch to start shipping?

##### **Geohot** [[00:01:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=103)]
So I'm going to San Diego the first two weeks of June. And we should have the first computer built then. And then I still think it'll probably be like eight more weeks before the first batch starts shipping. But it should be in Q1.

##### **Chrism** [[00:01:58](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=118)]
January, not June, right?

##### **Geohot** [[00:02:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=121)]
Sorry, yeah. January. I'll be there the first two weeks of January.

##### **Chrism** [[00:02:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=128)]
Yeah.

##### **Chenyu** [[00:02:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=133)]
Great. Sounds good. Okay, I think for this meeting, because the previous one was private and this one, I suppose, is public, do we want to go through the five points you listed? Or just talk in general about where tinygrad as a company or as a codebase is going? How does that sound?

##### **Geohot** [[00:02:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=163)]
Yeah, I think we can talk through the five points. And then anyone can chime in who's been working on it. So these five points are in tinygrad-dev.

##### **Chenyu** [[00:03:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=186)]
And I suppose we can also take some questions, if you have any, in the chat here. The grads-only VC channel or general?

##### **Geohot** [[00:03:19](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=199)]
Yeah, if you want to post things in general, if you have questions, that's good.

##### **Geohot** [[00:03:31](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=211)]
Okay, so you asked the question: what are programming languages going to look like in a world where LLMs are doing all the coding? Do programming languages still have any meaning? And I think that, yeah, they very much do. And I think there's basically two roles for that. One is as a way to specify what you want, right?

##### **Geohot** [[00:04:02](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=242)]
So if you tell an LLM, "Code me an MNIST trainer," if it hands you back a piece of assembly that trains MNIST, yeah, that might work from the perspective of, okay, you achieved the desired validation on the MNIST test set. But it won't work from the perspective of, okay, so now what did it do? How can I build on this? How can another agent build on this? It's a lot easier for an agent to understand the behavior of something from high-level Python code than it is from assembly language.

##### **Geohot** [[00:04:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=280)]
And you can just try that experiment. It's obviously true. So being able to concisely and accurately specify what you want, that's role one for a programming language. And then role two for a programming language is: how can you actually specify the implementation of what you want? So studying formally verifiable languages, I think, is a really good way to get at these two things. Usually these languages have a way to talk about the statement and then the tactics used to generate the proof.

##### **Geohot** [[00:05:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=312)]
And yeah, I don't see either of those things going away, ever. I think that's the new future of programming.

##### **Qazalin** [[00:05:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=326)]
Yeah, I can speak to this a little bit because I've been working on the SebV GEMM. So if you remember from last week, George tried a UIR version of the exact fastest RDNA 3 GEMM for float32.

##### **Qazalin** [[00:05:48](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=348)]
And right now, even though we have the exact same strategy implemented in UIR, it's 30% slower than assembly. That has to do with how things are lowered, which just means that we just haven't... Like, we're not done yet with this stuff. We need to get to the point where...

##### **Geohot** [[00:06:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=373)]
I mean, that was true about the Seb kernels too. So if you look at the Seb matrix optimization, yeah, he couldn't get... He left a lot of performance on the table by not going all the way down to assembly. So how's our RDNA 3 backend going to fix this?

##### **Qazalin** [[00:06:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=407)]
Yeah, I have the pictures here, between the Seb and the UIR. UIR is the second one. You see, it just spends more time in barriers.

##### **Geohot** [[00:06:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=419)]
Wait, is that Seb? You mean, is that kernel 5 or kernel 8?

##### **Qazalin** [[00:07:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=428)]
That's kernel 8. So these two implement the exact same tiling strategy. But the only difference is that the first one is handwritten assembly versus the second one. That's what LLVM generates for that type of thing.

##### **Qazalin** [[00:07:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=453)]
So yeah, I think for the RDNA backend, I want to get to the point where, first of all, I want it to be radically simple and just expose all this to the LLM. Because a lot of these look like, for example, instead of launching eight global loads and then doing a barrier and then LDS, you do four global loads and then do the barrier.

##### **Geohot** [[00:08:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=487)]
Do you have an example of the UIR syntax of assembly?

##### **Qazalin** [[00:08:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=492)]
UIR syntax of the assembly?

##### **Geohot** [[00:08:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=496)]
Yeah. So right before we do the assembly rendering, can you show me what the UIR looks like for it?

##### **Qazalin** [[00:08:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=506)]
That one?

##### **Geohot** [[00:08:28](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=508)]
Yeah. Because the other thing that we want to do here is we want to be able to express fully every level of the optimization in the UIR. Like, we should be able to gradually...

##### **Geohot** [[00:08:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=521)]
Okay, so we have the one on the left. We have the one on the right, which is the slow one, right? Even if I'm hand-specifying it, even if we're not auto-generating it, can you hand-edit the UIR or LLM-edit the UIR to get it to turn into the one on the left?

##### **Qazalin** [[00:08:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=539)]
Not yet, because register allocation is not in the...

##### **Geohot** [[00:09:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=544)]
No, no, that's not what I mean. You don't need to do register allocation, right? I'm saying I want to be able to embed kernel 8 in UIR. You can hand-allocate all the registers.

##### **Qazalin** [[00:09:21](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=561)]
Oh, so it's just like a bunch of calls then?

##### **Geohot** [[00:09:24](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=564)]
Sure. Yeah. Can I see what the syntax for that looks like?

##### **Qazalin** [[00:09:34](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=574)]
Yeah, I'll post this. But you can do `UOp.ins` now. Or like some UOp, and then `.ins` the operation. But the problem is that there's no AFTER alloc in the graph expressing the writes.

##### **Geohot** [[00:09:57](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=597)]
I would just focus on that. I would just focus on, not for the Python syntax, not for `UOp.ins` Python syntax, but for the exported UIR. I want the exported UIR assembly to look like good assembly. Does this make sense?

##### **Qazalin** [[00:10:25](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=625)]
To look like good assembly.

##### **Qazalin** [[00:10:35](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=635)]
Well, you don't need the AFTERs. It's just cleaner with the AFTERs. You can just manually put the calls in the sources, I guess, if you really want.

##### **Geohot** [[00:10:45](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=645)]
Again, we're getting into low-level stuff here. I think I've clearly defined what I wanted here. Is it clear what I wanted, or...?

##### **Qazalin** [[00:11:02](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=662)]
Well, you want a clean syntax for the assembly that can have kernel 8 in UIR?

##### **Geohot** [[00:11:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=670)]
I want kernel 8 in UIR.

##### **Qazalin** [[00:11:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=675)]
Mm-hmm. Yeah, I can work on cleaning that up. Right now, you would have to have a LINEAR of the CALLs, which is what we have. That's clean.

##### **Geohot** [[00:11:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=696)]
Even if it's a LINEAR of the CALLs, I want to see what it is, and I want to see what the plan is to improve it.

##### **Qazalin** [[00:11:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=701)]
Mm-hmm.

##### **Geohot** [[00:11:45](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=705)]
How good... Nimlgen, this is for you. How good is our JIT at exporting UIR?

##### **Nimlgen** [[00:12:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=721)]
It doesn't export any UIR, so yeah.

##### **Geohot** [[00:12:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=728)]
I want to move...

##### **Nimlgen** [[00:12:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=730)]
Yeah.

##### **Geohot** [[00:12:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=732)]
Yeah, I want to move the JIT to exporting safetensors files that have UIR in the metadata that runs them.

##### **Nimlgen** [[00:12:23](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=743)]
Yeah.

##### **Geohot** [[00:12:27](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=747)]
And then I want that to be as lowered as possible.

##### **Nimlgen** [[00:12:34](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=754)]
Yeah. Do we want to export weights in the same file, or just maybe as a flag?

##### **Geohot** [[00:12:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=763)]
Yeah, so it should be a safetensors file. So the weights should be in the safetensors file.

##### **Nimlgen** [[00:12:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=770)]
Okay.

##### **Geohot** [[00:12:52](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=772)]
And then, yeah, to get at them, you can...

##### **Nimlgen** [[00:12:57](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=777)]
Yeah, okay.

##### **Geohot** [[00:12:58](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=778)]
Go ahead.

##### **Nimlgen** [[00:12:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=779)]
Yeah, I mean, Mojo kind of has a similar thing, but they reference the original weights. Because I think if we want to... I don't know if we want to add this.

##### **Geohot** [[00:13:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=790)]
Yeah, okay, I see what you're saying. I mean, maybe we do want that as a flag, sure, if you don't want to have to re-save the weights. Yeah, that makes sense.

##### **Chrism** [[00:13:21](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=801)]
We also ran into this issue...

##### **Geohot** [[00:13:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=816)]
Hey, Chris, go on.

##### **Chrism** [[00:13:38](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=818)]
Yeah, I was going to say, we also ran into this issue with the openpilot model, exporting the openpilot model, where we edit the weights. Like, we preprocess... So, for instance, if you set IMAGE, then we do some changes to the way the buffer looks, and so the weights are different.

##### **Geohot** [[00:13:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=835)]
Yeah.

##### **Chrism** [[00:13:56](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=836)]
That would be an ONNX...

##### **Geohot** [[00:13:57](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=837)]
I mean, yeah, then maybe there's two ways to export it, right? One way to export it is the safetensors file that has the weights built into it. And the other way to export it is just a UIR file that has the disk tensors just as whatever they were constructed with.

##### **Chrism** [[00:14:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=855)]
Yeah.

##### **Geohot** [[00:14:19](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=859)]
But yeah, my point is, we have to get to the point where this thing is exporting a UIR file, and it's very, very fast to... Like, the compilation needs to be entirely offline. It outputs UIR, whether that's in a file or whether it's in the metadata, and then it can load it and it can start up the LLM engine instantly.

##### **Nimlgen** [[00:14:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=884)]
Yeah, I see.

##### **Geohot** [[00:14:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=895)]
Like, I almost want to split tinygrad into different repos. But hopefully we can do this in our heads well enough that we can actually do this. But there's a big difference between... Okay, so what is mixins, right? Mixins is this thing that defines, at a high level, what you want to run, right? Now, what is runtimes? Well, runtimes should take a single piece of UIR and execute it. And then everything in the middle is this compiler that turns high-level UIR into UIR that can actually be executed on the GPU.

##### **Geohot** [[00:15:34](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=934)]
I think there's been some good moves towards that. I like how the device is now fully specified in the device string, that kind of stuff.

##### **Nimlgen** [[00:15:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=950)]
Yeah, so we're kind of close to that. I have a separate script in `extra`, I'm not sure it's merged, that actually can save these to safetensors. We just need to switch comma to safetensors. And yeah.

##### **Geohot** [[00:16:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=966)]
I want to switch comma, and I want to get LLM starting up instantly. This is kind of what I'm saying also about the prefill and decode and slop kernels, right? How many JITs does the LLM server need? Has anyone been looking into this?

##### **Geohot** [[00:16:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=986)]
B1TG, do you know this?

##### **B1tg** [[00:16:32](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=992)]
We have a prefill JIT and a decode JIT.

##### **Geohot** [[00:16:37](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=997)]
We have a single prefill and decode JIT? Because I think we're going to need multiple.

##### **B1tg** [[00:16:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1004)]
Yeah, you mean for different chunk sizes?

##### **Geohot** [[00:16:48](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1008)]
For different chunk sizes, yeah. So we have different chunk sizes on prefill. We have different speculative stuff for decode. But we need to get out of this mindset of `llm/model.py` being nice code. We need to just move that to slop kernels. And the only thing that should be left in tinygrad is just the executor that imports the two JITs. Here's your JIT for prefill. Here's your JIT for decode. Run those JITs.

##### **Geohot** [[00:17:22](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1042)]
And I want those JITs to be precompiled so that your second startup of LLM starts the engine up in weight load time, right? Your primary overhead should be loading the weights. And we should be able to do that very fast because we have a very good engine to read from disk.

##### **Geohot** [[00:17:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1061)]
I want to see `llm.py` starting up in two seconds. I want to see adding new models to `llm.py` not being a hand thing where we have to keep this file pretty. Those days are over. We have to move that into slop kernels. And then slop kernels is no longer MoE GEMV. Slop kernels is decode and prefill.

##### **Nimlgen** [[00:18:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1093)]
Yeah, that's definitely doable. I mean, I had exactly that with Codex done, but it was quite ugly. But yeah, okay. I'll focus on that.

##### **Geohot** [[00:18:24](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1104)]
Oh, you had which with Codex?

##### **Nimlgen** [[00:18:27](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1107)]
I mean just loading the JITs, like in `llm.py`, and the startup was really, really fast. I don't really remember the exact numbers, but it was under five seconds for a 27B model.

##### **Geohot** [[00:18:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1120)]
Great, because that's where we have to be to make a competitive inference engine. And then we need to improve the actual runner. Maybe, Wozeparrot, have you been working on that?

##### **Wozeparrot** [[00:18:58](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1138)]
I'm getting back to it this week. I've been working on inference, or inference service, and then provisioning last week while I was in San Diego.

##### **Geohot** [[00:19:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1150)]
Yeah, I want to get the... We have all those extra... You know, what we're running in our current deployments is not what's merged into master.

##### **Geohot** [[00:19:24](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1164)]
Okay, so everybody should understand that they're part of this. I want to get models moved into slop kernels. I want to get JIT exports being UIR files. These are going to be UIR files that reference the weights on the disk, right? Maybe you have three UIR files for an LLM, right? You have the initialization one, you have the prefill one, and you have the decode one.

##### **Geohot** [[00:19:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1195)]
I don't know exactly how we're going to link it to the weights or what that's exactly going to look like. But what do you need to run an LLM? You need init, you need prefill, you need decode, and maybe you have prefill at 32, prefill at 256, decode at one, decode at four, a bunch of different things. And then the server, the Python code of the server, should be able to use whatever megakernel, right? Megakernel doesn't mean one kernel. Megakernel just means one JIT, right? A JIT is a megakernel.

##### **Geohot** [[00:20:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1233)]
We're going to know whether we're succeeding at this if we get tinygrad to be an inference engine that starts up in under five seconds and that has state-of-the-art performance across all these different LLMs. And then, also, if we can merge slop.

##### **Geohot** [[00:20:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1250)]
And that brings me to the next point, which is formal verification. If you're given a decode JIT, can we formally verify that that decode JIT implements the model?

##### **Chenyu** [[00:21:09](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1269)]
I'm pretty sure the answer is no, but practically, probably.

##### **Geohot** [[00:21:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1276)]
Why would the answer be no?

##### **Chenyu** [[00:21:22](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1282)]
I mean, if you mean you can verify by enumerating all the possible input states and checking against some reference, then maybe.

##### **Geohot** [[00:21:31](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1291)]
Yeah, that might be fine. I mean, I'm...

##### **Chenyu** [[00:21:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1296)]
I think I linked the other talk from the Torch team because they are kind of also thinking about the same thing.

##### **Geohot** [[00:21:46](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1306)]
Yeah.

##### **Chenyu** [[00:21:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1307)]
So we can... A lot of verification kind of holds true for theoretical stuff. A lot of implementations, less so.

##### **Geohot** [[00:22:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1327)]
So here's kind of where I'll draw the line. I don't care if... Okay, so one of the distinctions that I always talk about is the distinction between safety and security. So safety is somebody accidentally writes a bug. Security is somebody is actively looking for a bug.

##### **Geohot** [[00:22:29](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1349)]
And I would really like it if our formal verification is good enough to a security standard. It doesn't have to be perfect, but we can red-team this with LLMs, right? I want our formal verification to be good enough that there's nothing that the LLM can generate that's incorrect, even when it's trying. Do you think we can get there?

##### **Chenyu** [[00:22:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1379)]
So you want to check the implementation against the spec?

##### **Geohot** [[00:23:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1384)]
Yes.

##### **Chenyu** [[00:23:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1386)]
And this spec is supposed to be a lot simpler than the implementation?

##### **Geohot** [[00:23:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1393)]
Yeah, it should be. If you said, like, "Write the decode step for an LLM," it's very simple.

##### **Chenyu** [[00:23:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1406)]
Let's just say we have a matmul. And our spec is very simple, assuming we can just say matmul. Or I guess ADD, even. So our spec, we literally have an ADD as a UIR, and it just adds two things together. And we have an arbitrary implementation of that ADD, and we want to check the ADD implementation against the... Does it really do an ADD? That's what you mean?

##### **Geohot** [[00:24:00](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1440)]
Yeah. But I mean, I want to check it for the whole decode step. I want the LLM to...

##### **Chenyu** [[00:24:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1444)]
Yeah, we need to check for ADD to check things that are much more complicated. And...

##### **Geohot** [[00:24:11](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1451)]
Sure, but...

##### **Chenyu** [[00:24:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1453)]
Okay, so for a practical implementation, I can see how that works. But I can also see that this is kind of impossible, to check arbitrary UIR and say, "Does it implement an ADD?"

##### **Geohot** [[00:24:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1473)]
Why? Why should this be hard?

##### **Chenyu** [[00:24:42](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1482)]
How do you do that?

##### **Geohot** [[00:24:46](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1486)]
To see if it implements an ADD?

##### **Chenyu** [[00:24:49](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1489)]
Yes.

##### **Geohot** [[00:24:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1490)]
Well, okay. So first, we need some model, right? For an integer, I think it's pretty easy, right?

##### **Chenyu** [[00:24:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1499)]
How?

##### **Geohot** [[00:25:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1501)]
If I want to see if something implements an ADD for an integer, then I can use something like Z3 and lower every UOp to Z3. And then say, you know, "Does this implement this? Are these two things equivalent?" Or if you want to talk about the proof, say you subtract the two and make sure that always equals zero.

##### **Geohot** [[00:25:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1526)]
So yeah, there's no difference between a spec and an implementation, right? They're both just UIR programs. The question that we want to be able to ask is, for two given UIRs, do these two UIRs behave the same? For some definition of the same.

##### **Chenyu** [[00:25:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1547)]
Yeah, I need to do more research on this, but I think it's not very useful to be too hand-wavy on a lot of these, like the definition of "the same," or what we practically can validate. Because these things, pushed to the limit, probably aren't that useful.

##### **Geohot** [[00:26:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1568)]
So for integers, they should be the same, the same. This gets annoying with floating point.

##### **Chenyu** [[00:26:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1573)]
I think the only way to do this is to enumerate all the possible inputs to such an implementation and validate its outputs. I don't think there's a shortcut to doing this.

##### **Geohot** [[00:26:25](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1585)]
But of course there is. I can use an SMT solver. What do you mean?

##### **Chenyu** [[00:26:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1590)]
So an SMT solver cannot solve everything, and in some cases it just degrades to enumerating all the inputs.

##### **Geohot** [[00:26:37](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1597)]
Yeah, in the worst case, you maybe have to do that. In the absolute worst case. Again, this isn't like...

##### **Chenyu** [[00:26:42](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1602)]
Yeah, but for a proof, your worst case is your every case, right?

##### **Geohot** [[00:26:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1607)]
Okay, I'll give you the halting exception. I just want something that never incorrectly proves that something is correct. If some things you give it, it runs for ten seconds, you can just say, "Okay, no, you have to make it simpler. Sorry, I can't prove that one."

##### **Chenyu** [[00:27:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1630)]
Okay, then yes. Yeah. Then it's a matter of how good the coverage of this system is.

##### **Geohot** [[00:27:20](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1640)]
Yeah. "To start, can formally verify a lot of different aspects like absence of data races, or out-of-bounds, or barrier divergence." I'm dealing with that right now in studentgrad.

##### **Geohot** [[00:27:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1650)]
Verifying the absence of data races is very hard. So studentgrad now has GPU kernels, but it's really, really hard, even for the CPU multithreaded ones, to be able to... One of the promises that I've made across the entire studentgrad course is that every program has a single deterministic output, right? But say I have ten threads, and they all write to the same address. What's the deterministic output?

##### **Chenyu** [[00:28:05](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1685)]
Do you guarantee the write order?

##### **Geohot** [[00:28:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1688)]
No. How can you?

##### **Sieds Lykles** [[00:28:19](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1699)]
Yeah, I've just been looking a little bit into what TensorLean does specifically. But yeah, I mean, something like different threads writing to the same address is just a data race. Like, there's no...

##### **Geohot** [[00:28:39](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1719)]
Yeah, I want to basically just not allow it.

##### **Geohot** [[00:28:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1724)]
So all the other rules in studentgrad I've been able to check for very simply. This one, I have not found a way. I've not found a good restriction, and I haven't been doing this by checking, right? The way that I've been doing a lot of the studentgrad stuff is not saying, "How do I check to make sure there's no data races?" But rather, "How do I construct a language such that you can't write data races, but such that that language is still useful?"

##### **Geohot** [[00:29:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1753)]
Oh, it's interesting. Okay, these people did PTX.

##### **Sieds Lykles** [[00:29:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1758)]
Yeah, they go quite far, actually. They really validate even the numerics in TensorLean.

##### **Geohot** [[00:29:28](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1768)]
UIR and PTX are pretty similar, but do they have a good plan for the float numerics?

##### **Sieds Lykles** [[00:29:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1773)]
I mean, I haven't looked at it that closely, but they do claim they bound the floating-point error of their kernels.

##### **Geohot** [[00:29:51](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1791)]
I mean, when I tried to do any of this stuff with studentgrad, it was really hard. So the way that I dealt with floating-point stuff in studentgrad was just, it has to be exact. You have to turn fast math off on your compiler.

##### **Sieds Lykles** [[00:30:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1806)]
Yeah.

##### **Geohot** [[00:30:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1808)]
But I think in tinygrad we want something that's a bit more flexible than that.

##### **Sieds Lykles** [[00:30:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1813)]
Yeah, I mean, you can treat them like reals and then it's pretty well defined. The numerics are very tricky. I don't know how they do it.

##### **Sieds Lykles** [[00:30:27](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1827)]
When it comes to the data races, I think what I was just reading is that you break the program up into different barriers, and then between two barriers, you can't have a thread read from an address and another one write to it.

##### **Geohot** [[00:30:54](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1854)]
Yeah.

##### **Sieds Lykles** [[00:30:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1855)]
I can sort of see how to do that in Z3.

##### **Geohot** [[00:31:02](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1862)]
Yeah, I mean, the race I proposed...

##### **Sieds Lykles** [[00:31:03](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1863)]
Like, you break it up into different barrier sections, and then within each section you check there's no...

##### **Geohot** [[00:31:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1870)]
Barriers aren't the thing to even worry about here. There's an even simpler data race to focus on, which is a write-write data race, right? Get rid of barriers, get rid of read-write. Read-write I can just completely exclude and I wouldn't even be that upset. But it's a write-write data race, that's the hard one, right? If I have a GPU, if I have a global buffer, and I have a write to that global buffer, I have to be able to prove that the writes to that global buffer are well ordered.

##### **Sieds Lykles** [[00:31:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1904)]
Yeah, I mean, you don't really have barriers within... You can have barriers for within locals, but...

##### **Geohot** [[00:31:52](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1912)]
No, but listen to what I'm saying. A barrier doesn't even matter. You have a single GPU program that just writes to global storage.

##### **Sieds Lykles** [[00:32:00](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1920)]
Yeah.

##### **Geohot** [[00:32:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1921)]
That's enough to create races, right? Because you don't have an ordering of the threads.

##### **Sieds Lykles** [[00:32:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1927)]
No. No, that's always a race condition.

##### **Geohot** [[00:32:14](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1934)]
Yeah. You know what? Just talking about that gave me an idea. What if I replace everything with atomics? What if there is no store, there's just an atomic? Like an atomic add.

##### **Sieds Lykles** [[00:32:29](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1949)]
Yeah, I mean, you can... You can have global barriers, but through semaphores or whatever.

##### **Geohot** [[00:32:39](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1959)]
You're losing me with the barrier. You don't need a barrier. If you have a single buffer that two threads write to, if they both write the same address...

##### **Sieds Lykles** [[00:32:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1970)]
Yeah, but if you can... I mean, an atomic write is just... If you just add a semaphore or some kind of barrier before the write, I don't know, you can...

##### **Geohot** [[00:33:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1988)]
If I add ordering to the write?

##### **Sieds Lykles** [[00:33:11](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=1991)]
Yeah. You can use a barrier to add ordering to the global writes.

##### **Geohot** [[00:33:21](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2001)]
Huh?

##### **Sieds Lykles** [[00:33:23](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2003)]
I mean, even if you do an atomic write, it's still maybe not well ordered.

##### **Geohot** [[00:33:32](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2012)]
Okay, let's be explicit about it. A barrier on a GPU is not going to synchronize any global writes.

##### **Sieds Lykles** [[00:33:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2021)]
No, I know. But you can create your own one. You can write it manually.

##### **Geohot** [[00:33:54](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2034)]
Oh, this is interesting. This link is interesting. Is everybody just talking about this now? Is this what everyone's realized the future is?

##### **Sieds Lykles** [[00:34:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2048)]
You mean the formal verification?

##### **Geohot** [[00:34:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2052)]
Yeah.

##### **Sieds Lykles** [[00:34:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2066)]
Yeah, I mean, especially in order to trust your LLMs, it's nice to have some kind of extra proofs.

##### **Geohot** [[00:34:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2087)]
Chenyu, can you lead this? Decide what we want to do for this, what we can do, what we can't do?

##### **Chenyu** [[00:34:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2095)]
Sure. I'll take a look. I linked one of the talks from this person, and the other one I just read from Ling.

##### **Chenyu** [[00:35:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2115)]
Cool. So practically, we want some notion of one UIR implements another UIR. Let's spec the thing.

##### **Geohot** [[00:35:29](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2129)]
Yeah, I think so. I think the question is simply: are two pieces of UIR equivalent?

##### **Chenyu** [[00:35:39](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2139)]
Great.

##### **Sieds Lykles** [[00:35:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2144)]
So there's also another separate approach which you can take, which is, if you define a large set of proven-correct rewrites, you can try and rewrite your specification into the generated, or like into your slop UIR. And if, under a correct rewrite, they're equivalent, then you know they're the same. It's kind of like...

##### **Chenyu** [[00:36:17](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2177)]
As a tactic?

##### **Sieds Lykles** [[00:36:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2178)]
You can think of an LLM doing sort of a beam search, but then instead of the very coarse actions you have now, you have very small transformations.

##### **Geohot** [[00:36:37](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2197)]
Yeah, I mean, I don't want to constrain the space that it finds, but sure. I could imagine the checker engine looking like that, right? A proof that you could generate that shows that the implementation matches your spec is a set of transformation rules that are proven correct themselves, that will take your spec to your implementation.

##### **Sieds Lykles** [[00:37:00](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2220)]
Yeah, and you could have an LLM generate the proof. It'd be very hard to find that automatically, I think.

##### **Geohot** [[00:37:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2232)]
Yeah, the LLM could generate it, or you can search for it. Probably kind of local. I don't think it's that hard. It's interesting. We could potentially put some of this on the LLM, right? We don't necessarily have to say the LLM outputs code and then we have some deterministic thing which can prove it equivalent. We can tell the LLM, "Hey, you need to prove this code equivalent, and here are the tools you get. Here are the tactics you get," right? You can think of all of our graph rewrites, our symbolic graph rewriter, our register allocator. All of these things are basically tactics.

##### **Sieds Lykles** [[00:37:46](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2266)]
Yeah.

##### **Geohot** [[00:37:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2270)]
Yeah, I think that's an interesting approach to it.

##### **Geohot** [[00:38:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2281)]
Okay, let's talk about our hardware for a minute. How's our PCIe resetter card coming?

##### **Chrism** [[00:38:09](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2289)]
Yeah, so I'm in Boston now, but when I go back to San Diego, those should be ready to set up and install.

##### **Geohot** [[00:38:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2298)]
Great.

##### **Chrism** [[00:38:19](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2299)]
Igor was saying he wanted to do some validation before I started actually plugging stuff into them. But as far as I understand, this should be good to go.

##### **Geohot** [[00:38:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2310)]
Do both of the cards work or just one of the cards, the FPGA cards?

##### **Chrism** [[00:38:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2316)]
So I bought two different kits of memory modules, and one of them was all one rev. Like, they're all the same SKU, but then they're different revs. And one of them seemed to work totally fine. And then the other one, I don't know, I messed around with it for a while and then Neon eventually convinced me that the rev is different. And as a result, the timings are very slightly different. And as a result, that checker is not capable of interfacing with that RAM.

##### **Chrism** [[00:39:09](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2349)]
So I don't know. I could mess around with it more, but...

##### **Geohot** [[00:39:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2355)]
I see. But one of them works?

##### **Chrism** [[00:39:17](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2357)]
Yeah.

##### **Geohot** [[00:39:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2358)]
Great. And is the other one still losing the USB connection? Because when I was testing it, it was just losing the JTAG.

##### **Chrism** [[00:39:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2366)]
No, no, I fixed that.

##### **Geohot** [[00:39:27](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2367)]
What was that?

##### **Chrism** [[00:39:28](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2368)]
I fixed that.

##### **Geohot** [[00:39:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2370)]
No, what was the issue?

##### **Chrism** [[00:39:32](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2372)]
Yeah, the issue was that the USB adapter that I had was just kind of faulty. I replaced it and it seemed to fix it.

##### **Geohot** [[00:39:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2380)]
Great. Yeah, I don't know if someone here wants to play with that. Maybe I'll work on this, agents to mess with FPGAs.

##### **Geohot** [[00:39:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2399)]
And yeah, starting to think about how much... Well, so what advantages could we potentially have making a chip? And I think that one of the big advantages is dtype. I think that everything's a lot simpler if the only matrix multiplies you have to do are FP4. An FP4 matrix multiplier doesn't look like a multiplier anymore. It looks like a bunch of logic gates.

##### **Geohot** [[00:40:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2443)]
So I think that stuff would be fun to play with, like doing these really small dtypes. These are research questions, like, when do dtypes break down? These big training runs now, what dtype are they being trained with? Is it FP4?

##### **Wozeparrot** [[00:41:05](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2465)]
Yeah, it seems like most of the new ones are all MXFP4.

##### **Geohot** [[00:41:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2496)]
All right. What else do we got?

##### **Chrism** [[00:41:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2503)]
Yeah, so I added that bzImage support. You can also put a 64-bit ELF in there, or a PVH ELF. So you can spin up a VM. Obviously, the trickiest part of that is now you have to set up everything that has to do with interfacing with the VM. So I added a thing that allows you to pull logs if you're an admin. And obviously, to pull logs...

##### **Geohot** [[00:42:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2535)]
What's a PVH ELF?

##### **Chrism** [[00:42:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2536)]
I think PVH, it's the thing that Xen uses. The way I set it up, it just happens to support all these. There's a flag for Cloud Hypervisor that just says, "Boot this file," and these are the files that it supports.

##### **Geohot** [[00:42:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2553)]
Oh, I see. Yeah, okay. A PVH ELF refers to... It's just like a note in an ELF. Okay, I see.

##### **Chrism** [[00:42:38](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2558)]
Yeah, and I think it includes some stuff. There's some hypervisor calls. We shouldn't plan our stuff around that, I don't think, because, I don't know, the hypervisor call stuff seems annoying.

##### **Geohot** [[00:42:51](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2571)]
Yeah, I mean, I think this is after we're good on the UIR JIT stuff. I think we start thinking about that. Any progress on the generation of the C code for the Chestnut?

##### **Nimlgen** [[00:43:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2596)]
Yeah, I've been working on this the previous week, and actually it works. Everything works, but I need to refactor a lot of it. It's kind of messy because all this new C stuff is a ton of new lines and we still have the old abstractions.

##### **Nimlgen** [[00:43:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2620)]
But it works. And I even booted, on the bare machine, all this HCQ stuff and booted GPUs, like on this VM... Not in VMs, but on the real tiny-s3, I guess. So yeah, I just exported the full JIT.

##### **Geohot** [[00:44:03](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2643)]
Wait, on tiny-s3? You got this all working on x86 without Linux?

##### **Nimlgen** [[00:44:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2650)]
Yeah.

##### **Chrism** [[00:44:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2652)]
Is it UEFI?

##### **Nimlgen** [[00:44:14](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2654)]
Yeah.

##### **Geohot** [[00:44:17](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2657)]
How does it communicate?

##### **Chrism** [[00:44:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2658)]
I can add UEFI if that's better.

##### **Nimlgen** [[00:44:23](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2663)]
No, no, that's definitely not a problem.

##### **Geohot** [[00:44:27](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2667)]
How does it send the tokens back?

##### **Nimlgen** [[00:44:32](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2672)]
So Neon just wrote the driver for the network card, and it just talked from the GPU kernel to this network controller. So basically, that's GPUs talking directly to the network controller.

##### **Geohot** [[00:44:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2699)]
Wait, this is kind of crazy. Did it set up an IP on the network controller?

##### **Nimlgen** [[00:45:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2708)]
I think so, yeah.

##### **Nimlgen** [[00:45:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2713)]
Yeah, and actually it was pretty fast. I mean, latency is definitely better. I can push that, I don't know, maybe in a separate repo because it's quite big for `extra` still. But yeah, it just ran the full Kimi at a decent number of tokens per second.

##### **Geohot** [[00:45:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2736)]
Where I eventually want to go with this is not quite like... I don't think that we should have to generate a new ELF for each kernel compilation. I think we want it to be a fixed ELF, and then it can... It's like a bootloader.

##### **Chrism** [[00:46:03](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2763)]
Yeah, we could put a RAM disk in there too. It's pretty simple.

##### **Geohot** [[00:46:11](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2771)]
I don't know if we need a RAM disk. I'm just saying that it has some kind of control interface, right? This is something that's written in tinygrad. It's a bootloader, and the bootloader itself can... Maybe the only thing it has to be able to do is upload code and jump to code.

##### **Nimlgen** [[00:46:34](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2794)]
Oh, yeah. Actually, that also should be possible. I reimplemented it in remote, the new remote which is called `serve2`. It's basically in UOps, and it can just load the program and execute it. So basically the interface we talked about. And it's possible to use those UOp files with the bootloader. I mean, with all this x86 stuff. So yeah.

##### **Chrism** [[00:47:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2832)]
So just for the sake of not having to reimplement all of TCP/IP, I also started putting into the VMs a virtual function of the Mellanox cards. So then you can do RoCE, and they should all be able to talk to each other. And then you don't have to reimplement everything, like make a DHCP client and all this stuff.

##### **Geohot** [[00:47:38](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2858)]
What's a virtual function?

##### **Chrism** [[00:47:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2861)]
So I was talking to Neon about this, about, okay, how do the cloud providers actually pass their network cards into their VMs? This is the way they do it. Basically, your PCIe device has this physical function, and then you can break that up into a whole bunch of different virtual functions, and then each of these virtual functions you can pass into a VM.

##### **Chrism** [[00:48:10](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2890)]
The nice thing is, from just the host perspective, you can do some nice orchestration stuff where you can say, "Okay, this thing has this MAC address, and the client is not allowed to change the MAC address of this thing," and stuff like that.

##### **Geohot** [[00:48:22](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2902)]
Yeah, cool. I mean, as long as it's zero overhead, that's totally fine.

##### **Chrism** [[00:48:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2906)]
Yes. It's all offloaded onto the card. And moreover, you get put onto a network that is just your user on Iris. So all of your VMs are able to talk to each other over this network. But you shouldn't be able to talk to anyone else's stuff, and that's all with VLANs.

##### **Geohot** [[00:48:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2927)]
Cool. Oh, is that what we're using now for the token server?

##### **Chrism** [[00:48:53](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2933)]
No. Right now, that goes over the virtio network.

##### **Geohot** [[00:49:01](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2941)]
Is that creating some kind of tunnel or something?

##### **Chrism** [[00:49:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2944)]
Yeah, it does an SSH tunnel.

##### **Geohot** [[00:49:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2948)]
Yeah. We need to also improve the... Right now, we had the uncensored GLM-5.3. I had to restart it. And that's all bespoke. We should just have ways to deploy. We need to get good autoscaler stuff kind of working. But part of this is also, we need to get those running master and not some LLM hack branches.

##### **Chrism** [[00:49:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2973)]
Yeah. The way that I had to redeploy those to be on the new... I changed some of the software, and to redeploy them I just asked an LLM to SSH in and figure out what's running and then create it again. But that's obviously not a great solution.

##### **Geohot** [[00:49:46](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=2986)]
Yeah, that's what I did too. But we should also get the stuff merged into Chestnut that's like the exec backdoor. Right now I don't think we have the exec backdoor in there. But we should leave all the other functionality of the Chestnut firmware itself. There's no reason to remove it. We should also add something that's capable of jumping to code.

##### **Geohot** [[00:50:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3008)]
We should get that merged into Chestnut sooner rather than later, just so it always works.

##### **Chrism** [[00:50:15](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3015)]
Yeah.

##### **Nimlgen** [[00:50:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3016)]
Yeah, I can do that. I have that.

##### **Geohot** [[00:50:20](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3020)]
Great. I mean, it should be short. Yeah, that kind of takes it over.

##### **Geohot** [[00:50:28](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3028)]
Is anyone else doing stuff?

##### **Chrism** [[00:50:29](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3029)]
Speaking of those VMs, I'll just say real quick, there's a couple people who have had VMs that have been open for a very long time. And this makes it tricky for me when I want to make updates because the host...

##### **Geohot** [[00:50:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3041)]
Feel free to delete them. Feel free to delete them. Yeah, if your VM's up for more than seven days...

##### **Chrism** [[00:50:53](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3053)]
Yeah. Okay, Nimlgen, fair warning. I'm probably going to delete your VM. Maybe you want to delete it yourself in case there's something important on there.

##### **Nimlgen** [[00:51:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3067)]
I'll delete it.

##### **Geohot** [[00:51:11](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3071)]
Yeah, I think the rule is, if a VM is alive for more than seven days, you don't have to ask permission to delete it. And if someone wants to keep a VM alive for more than seven days, they should post special about it.

##### **Chrism** [[00:51:23](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3083)]
Yeah, sounds good.

##### **Geohot** [[00:51:35](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3095)]
How's our benchmarking stuff look?

##### **Chrism** [[00:51:40](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3100)]
So I've moved some of the benchmarks to run in PR CI. Not all of them yet. Some of them are still kind of too slow to do that. And in particular...

##### **Chenyu** [[00:51:57](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3117)]
Sorry, go ahead.

##### **Chrism** [[00:51:58](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3118)]
Sorry. I was just going to say, mostly focusing on the AMD stuff. So I think the LLM benchmarks for NVIDIA are really slow because BEAM is enabled. And then if you remove BEAM, obviously the results of the benchmarks are horrible because we don't have any slop kernels for that.

##### **Chenyu** [[00:52:22](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3142)]
I think given the limited resources, it's probably fine to disable some of the BEAM tests. I was going to say, we should also consider, since we are moving more and more benchmarks into every PR, we can do less in the `update_benchmark` branch. It doesn't need to run things twice.

##### **Chrism** [[00:52:51](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3171)]
Yeah, that's a good point. In fact, you may be able to just get away with saying, if it does run in a PR, then don't run it on `update_benchmark`. Although, no, that's not...

##### **Chenyu** [[00:53:05](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3185)]
It does different things.

##### **Chrism** [[00:53:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3187)]
Yeah, okay, I'll look at that.

##### **Geohot** [[00:53:09](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3189)]
I want to get rid of this distinction altogether. Like, how's that going? I don't want there to be an `update_benchmark` anymore. We just have our stuff that runs.

##### **Chrism** [[00:53:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3198)]
So we still have the stuff that doesn't run in VMs. For instance, the commas, which we can probably get away with sandboxing a little bit better right now. And then I think we'll probably get away with running that in PRs.

##### **Geohot** [[00:53:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3210)]
I thought the commas erase themselves every time.

##### **Chrism** [[00:53:34](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3214)]
Yeah, it's true. No, it should be fine. But then the Macs also. The Macs are the...

##### **Geohot** [[00:53:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3224)]
Oh, the GPU Mac is not in a VM.

##### **Chrism** [[00:53:47](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3227)]
Yeah.

##### **Geohot** [[00:53:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3230)]
How much does a VM slow it down?

##### **Chrism** [[00:53:54](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3234)]
The problem is it's not really the same GPU. Like, it's pretending to be some iOS GPU, some iPhone GPU, I think.

##### **Geohot** [[00:54:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3244)]
Is it still fast? Maybe it's fine.

##### **Chrism** [[00:54:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3248)]
I'll have to double-check again, but I feel like I remember looking at it and it was kind of inconsistent. Like, you get inconsistent results. But I can double-check again.

##### **Geohot** [[00:54:18](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3258)]
Well, you get inconsistent results if there's other stuff, like more VMs running on the machine, or you get inconsistent results if there's just one?

##### **Chrism** [[00:54:25](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3265)]
Yeah, if you had multiple VMs.

##### **Geohot** [[00:54:28](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3268)]
Yeah, I mean, we might have to just have it grab all the VMs. Like, this VM is an exclusive VM, right?

##### **Chrism** [[00:54:35](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3275)]
Yeah, yeah.

##### **Geohot** [[00:54:39](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3279)]
And again, these only run on our pull requests anyway. But I think the process here that I want to move to is, I want to move to everything being in VMs and everything running on every pull request. There shouldn't be a distinction anymore.

##### **Chrism** [[00:55:00](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3300)]
Yeah, that makes sense. And then, so then...

##### **Chenyu** [[00:55:02](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3302)]
Even for external PRs?

##### **Geohot** [[00:55:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3306)]
No, no. Just for anything that runs in our CI.

##### **Chenyu** [[00:55:11](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3311)]
What do you mean by "our CI"?

##### **Chrism** [[00:55:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3312)]
For these BEAM tests, like, for instance, NVIDIA LLM tests, right? If we don't BEAM that, then the performance is not good. But it's also very slow to BEAM.

##### **Geohot** [[00:55:30](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3330)]
I want to just put an LLM on making BEAM fast. Why is BEAM so slow? It shouldn't be that slow. I just need someone to care a little about BEAM, and I think we can make BEAM 10x faster.

##### **Chrism** [[00:55:45](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3345)]
I did look into it a little bit, but a lot of the changes seemed pretty... So there's this one thing with `BEAM_UOPS_MAX`. That doesn't work. But all these changes are somewhat invasive and complicated. And I'm kind of like, well, if we're going to delete this thing anyway, then I don't know how much I want to put into it.

##### **Chenyu** [[00:56:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3367)]
So I think as we are moving towards a slop kernel and kind of a proof approach, we probably want to redo this. For example, for BEAM, it just needs to show the actions that BEAM has taken and benchmark that. So instead of trying to search again for every run, you just need to assert the best speed we can get from the implementation.

##### **Geohot** [[00:56:44](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3404)]
I don't know how I feel about that. You mean just caching the BEAM permanently?

##### **Chenyu** [[00:56:48](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3408)]
No, no. It depends on how good our equivalence or BEAM action system is. It just needs to save the proof, then we benchmark that.

##### **Geohot** [[00:57:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3424)]
Yeah, but you're saying cache the actions.

##### **Chenyu** [[00:57:08](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3428)]
Cache the actions? No, not...

##### **Geohot** [[00:57:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3432)]
I mean, instead of searching for the actions, you want to cache it, right?

##### **Chenyu** [[00:57:14](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3434)]
I want that solution to be part of the repo.

##### **Geohot** [[00:57:20](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3440)]
Yeah, okay. Whether you cache it in a cache or whether you cache it as part of the repo.

##### **Chenyu** [[00:57:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3446)]
Yeah, so there are two cases where this can change in the dashboard, right? One is some code change or implementation change such that the same actions either become faster or slower. The other is a different action is now faster.

##### **Geohot** [[00:57:52](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3472)]
The other thing I think we can do is slop heuristics.

##### **Chrism** [[00:58:02](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3482)]
Yeah, that's kind of the same thing, right?

##### **Geohot** [[00:58:07](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3487)]
Yeah, basically. But slop heuristics could maybe even be more universal than that.

##### **Geohot** [[00:58:13](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3493)]
There's someone at my door, so I don't... You can leave that.

##### **Geohot** [[00:58:29](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3509)]
Cool. How's the tinybox provisioning? Are those shipping?

##### **Wozeparrot** [[00:58:36](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3516)]
Yeah, a lot are shipping now.

##### **Geohot** [[00:58:39](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3519)]
Excellent. Great. Everybody enjoy your tinyboxes. They're finally shipping. I retweeted someone who got one. They looked like they were happy with it.

##### **Chrism** [[00:58:54](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3534)]
Oh, one more question about the benchmarks. What about multi-GPU? Because if we open a lot of PRs, that's really going to start hammering the amount of stuff that we have, the amount of VMs we can run.

##### **Geohot** [[00:59:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3552)]
I mean, is that a problem? It'd be faster, obviously.

##### **Chrism** [[00:59:17](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3557)]
I mean, it just might make it slower. We certainly want the multi-GPU stuff to be as fast as we can possibly make it if we're going to run a lot of...

##### **Geohot** [[00:59:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3566)]
I'd like to keep it. I'd like to just do less search, optimize everything. But yeah, I don't want to have two distinct things anymore. I just want to have, you know...

##### **Chrism** [[00:59:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3581)]
Yeah, that makes sense.

##### **Geohot** [[00:59:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3583)]
CI is CI.

##### **Chrism** [[00:59:45](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3585)]
Okay. I might slim down multi-GPU a lot to be more like tests than benchmarks, to make sure multi-GPU still works.

##### **Chenyu** [[00:59:55](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3595)]
Yeah, I think feel free to just trim the benchmarks as far as you want. And if someone really wants a certain benchmark, they will complain and we will address it. Because by default, no one really deletes a test or benchmark. It just grows over time.

##### **Geohot** [[01:00:12](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3612)]
Yeah, like Elon says, if you're not putting 10% back, you're not deleting enough.

##### **Chenyu** [[01:00:20](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3620)]
I don't know. I just probably deleted half of the tests and no one complained.

##### **Geohot** [[01:00:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3626)]
Great.

##### **Chenyu** [[01:00:31](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3631)]
Okay. Any year-end conclusion for the meeting?

##### **Geohot** [[01:00:38](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3638)]
I've been working on the course.

##### **Geohot** [[01:00:43](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3643)]
Oh, yeah, we should probably do that. Want to do it?

##### **Wozeparrot** [[01:00:46](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3646)]
Yeah, I'll do it.

##### **Chenyu** [[01:00:49](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3649)]
Release?

##### **Wozeparrot** [[01:00:51](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3651)]
Yeah, release.

##### **Chenyu** [[01:00:52](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3652)]
Great.

##### **Wozeparrot** [[01:00:54](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3654)]
Year-end release.

##### **Geohot** [[01:00:57](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3657)]
Year-end release.

##### **Chenyu** [[01:00:59](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3659)]
Sure.

##### **Geohot** [[01:01:04](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3664)]
I think, sort of for a year-end conclusion, I've been working a lot on the course. It's just so interesting, like, why exactly are people learning this when LLMs can do it? But then at the same time, if you don't learn it, how do you even know what to ask the LLM to do? So I think it's all still pretty relevant.

##### **Geohot** [[01:01:26](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3686)]
And I think by the end of the course, we're going to have an extremely solid UIR set that's going to be in tinygrad too.

##### **Chenyu** [[01:01:38](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3698)]
Oh, we should discuss MAP probably next week.

##### **Geohot** [[01:01:42](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3702)]
Yeah, we could discuss MAP next week. I mean, MAP is just... Actually, I can just rename UNSHARD to MAP. UNSHARD is literally just MAP. They're identical. The only thing that I don't like about UNSHARD is that it has an axis, and you don't need an axis. The axis is not required for the UOp. The axis only exists because of how we implement the rangeify, how we implement the MULTI pass right now.

##### **Geohot** [[01:02:06](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3726)]
But we shouldn't implement the MULTI pass like we do right now. We should implement it like I did it in studentgrad. MAP works in studentgrad, and we should basically implement that in tinygrad too.

##### **Geohot** [[01:02:16](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3736)]
Instead of MULTI moving UNSHARD through the movement ops, you want to just solve this in rangeify. MAP is like a constraint.

##### **Geohot** [[01:02:33](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3753)]
Yeah, I'll work on that this week. This will be my PR for tinygrad. I'll get MAP in there.

##### **Chenyu** [[01:02:41](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3761)]
Okay, sounds good. I think that's it for this meeting. Thank you, everyone. See you next week. Bye-bye.

##### **Geohot** [[01:02:50](https://www.youtube.com/watch?v=71YH_FIg4Pk&t=3770)]
Bye. Happy holidays.
