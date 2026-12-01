# 2026-12-01 Meeting

### Meeting Agenda

**Time:** new meeting #48, 12/1 12pm Hong Kong time
- token service launch
- most of benchmarks CI will be under 3 minutes and run on all PRs
- compile will mean compile, and SCACHE=2 will make everything very fast to start up (should be default for release)
- llm startup time will be under 5 seconds for most LLMs once cache is warm
- new rangeify will be merged along with similar simplifications
- inkling/deepseek flash will be well supported
- qualcomm + x86 emulators merged in clear framework, x86 backend is clean and matches the emulator
- release done with slopkernels included as UIR; generate with `python -m slopkernels`


### Audio

[Youtube Link](https://www.youtube.com/watch?v=_WGLFBECV8E)

### Highlights

- **[Token Service: Shared Keys](#wozeparrot-000237)**: Employees need to switch off the shared keys. Chenyu proposed announcing a 7-day deadline for migration, and Wozeparrot will post it in the comma Slack. Usage is good, and several bugs found by LLMs are fixed.
- **[Dashboard & Account Balance](#wozeparrot-000648)**: The dashboard only tracks token usage. Credit balances are available per account through the admin CLI or API. Chenyu wants the dashboard to show what usage would cost if the team were charging.
- **[VM Autoscaling](#chrism-000349)**: Chrism wants to change how the VMs work, which means retiring the Qwen and GLM Flash VMs. He could avoid downtime by scaling up replacements first, but Wozeparrot said there is no easy scale-up/down yet (George provisions VMs manually) and will look into it this week.
- **[Machine Room Humidity](#chrism-000531)**: With heavy rain coming to San Diego, Chrism wants humidity watched closely. Wozeparrot said environment control is back on, and the two will monitor whether the intakes make a difference given how strong the exhaust is.
- **[Public Benchmark Dashboard](#wozeparrot-000754)**: Public stats were lost when metrics went private. Grafana can't publicly share dashboards with variables, so Wozeparrot made a hard-coded public version. Chenyu found "Values must be in ascending order" errors and asked for an investigation.
- **[Benchmark CI Under 3 Minutes](#chrism-001028)**: Chrism will hold off on Macs and comma devices because security requires VMs, and will move everything else to his new stateless, PXE-booted VM system. Chenyu said to prioritize LLM serving and slop kernel benchmarks and do less BEAM search.
- **[Compile Means Compile](#nimlgen-001355)**: Nimlgen moved device opening out of HCQ compilation and reshuffled the passes. Next he will merge the two SCACHE caches into one, clean up JIT, and work on LLM startup time. The PM4 change that made AMD faster is merged.
- **[Tracking LLM Metrics](#wozeparrot-001736)**: LLM startup time and prefill tokens per second are not tracked yet. Chenyu asked to add both, especially to follow the under-5-second startup goal. Chrism noted that `extra/bench_log` is awkward because it only logs one thing at a time.
- **[New Rangeify PR](#chenyu-002040)**: Chenyu likes the idea but counted at least five independent concepts, so it can't be merged in one go. He asked for it to be split into pure cleanups and behavior changes justified with tests, noting that some regressions in the PR were not addressed.
- **[Removing Stale TODOs](#chenyu-002436)**: Chenyu had AI delete many outdated TODOs, since external contributors' AI tools often pick them up. Others should remove any of their own that no longer matter.
- **[x86 and Emulator Framework](#qazalin-002708)**: Qazalin is working to make the x86 backend match the emulator, starting with a register allocator fix this week and emulators next week. A Qualcomm emulator written by Kimi already passes its tests. The goal is infrastructure that is easy for agents to extend.
- **[RANGE to BACKEDGE](#qazalin-003037)**: On Raine's PR, Qazalin said RANGE should only be removed for assembly-like backends (LLVM, PTX, NIR, x86) and kept for C-style backends. He also asked to simplify the BACKEDGE conversion function.
- **[Release with slopkernels](#wozeparrot-003334)**: Wozeparrot will look into modifying the GitHub Actions release workflow to also generate slopkernels (`python -m slopkernels`).
- **[CI Speed & Process Replay](#chenyu-003549)**: Chenyu said to focus on removing slow or repeated tests, including BEAM tests, and wants scheduling process replay back. He measured less than about 5% overhead for kernel and Z3 process replay, though Qazalin and Chrism noted the schedule graph is large and slow to pickle.

### Transcript
##### **Chenyu** [[00:00:00](https://www.youtube.com/watch?v=_WGLFBECV8E&t=0)]
Yeah, let's get started. George is out, so I think we just go through this and next week we can go through this again. That's kind of my plan for the meeting. Let me know if you want to add some items to this. For company update, do we have anything? I think we start with the token service. How does our token service look like?

##### **Chenyu** [[00:00:45](https://www.youtube.com/watch?v=_WGLFBECV8E&t=45)]
Wozeparrot, can you comment on this?

##### **Chrism** [[00:00:49](https://www.youtube.com/watch?v=_WGLFBECV8E&t=49)]
Yes. Give me one second to move somewhere quieter. Uh, I do have one thing to say about the token service, uh, which is that I want to change how the VMs work. Maybe I can set it up so we can autoscale and not have any downtime. But there may be a slight blip in the service for a second.

##### **Chenyu** [[00:01:50](https://www.youtube.com/watch?v=_WGLFBECV8E&t=110)]
Let's see. I see some Kimi... Tokens by user, tokens by account. How is this sorted? I just clicked on the prompt.

##### **Wozeparrot** [[00:02:16](https://www.youtube.com/watch?v=_WGLFBECV8E&t=136)]
Yeah, you can click on it.

##### **Chenyu** [[00:02:18](https://www.youtube.com/watch?v=_WGLFBECV8E&t=138)]
We have comma using 1.73 billion... Is this output tokens?

##### **Wozeparrot** [[00:02:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=148)]
If you sort by total tokens, that's input and output. Or you can sort by output tokens exclusively.

##### **Chenyu** [[00:02:36](https://www.youtube.com/watch?v=_WGLFBECV8E&t=156)]
I see.

##### **Wozeparrot** [[00:02:37](https://www.youtube.com/watch?v=_WGLFBECV8E&t=157)]
I want to mention one thing. If you're an employee here, please switch off the shared keys.

##### **Chrism** [[00:02:46](https://www.youtube.com/watch?v=_WGLFBECV8E&t=166)]
Should I ask them to switch to their own keys? Do we have a nice way for them to enroll?

##### **Wozeparrot** [[00:02:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=174)]
Yeah, just use the same link.

##### **Chenyu** [[00:02:57](https://www.youtube.com/watch?v=_WGLFBECV8E&t=177)]
Can you just pin that link?

##### **Chrism** [[00:03:01](https://www.youtube.com/watch?v=_WGLFBECV8E&t=181)]
Yeah, can you send that somewhere? I'm not sure I know which link.

##### **Chenyu** [[00:03:06](https://www.youtube.com/watch?v=_WGLFBECV8E&t=186)]
I think the easiest would be to announce that in seven days the shared key will be disabled, and people should migrate.

##### **Wozeparrot** [[00:03:19](https://www.youtube.com/watch?v=_WGLFBECV8E&t=199)]
Yeah, that makes sense. I'll post in the comma Slack.

##### **Chenyu** [[00:03:22](https://www.youtube.com/watch?v=_WGLFBECV8E&t=202)]
Yeah, just let them know, set a deadline, and they should... It's easiest.

##### **Wozeparrot** [[00:03:32](https://www.youtube.com/watch?v=_WGLFBECV8E&t=212)]
It seems like we have good usage. There are a bunch of bugs that LLMs found that are fixed. So it should be a lot more stable now. Chris, I slightly missed your part about autoscaling.

##### **Chrism** [[00:03:49](https://www.youtube.com/watch?v=_WGLFBECV8E&t=229)]
I want to switch how the VMs work, which means I have to retire the VMs that run Qwen and GLM Flash.

##### **Chrism** [[00:04:04](https://www.youtube.com/watch?v=_WGLFBECV8E&t=244)]
The more I think about it, there shouldn't be any service interruptions, because I can scale up the replacement VMs and then scale down the existing ones. But that assumes scaling up the VMs is easy to do.

##### **Wozeparrot** [[00:04:20](https://www.youtube.com/watch?v=_WGLFBECV8E&t=260)]
No, we haven't really thought about this. This is something I was going to look into this week.

##### **Chrism** [[00:04:25](https://www.youtube.com/watch?v=_WGLFBECV8E&t=265)]
We'll not switch that over until you have an idea of how you want to do that. Yeah.

##### **Wozeparrot** [[00:04:31](https://www.youtube.com/watch?v=_WGLFBECV8E&t=271)]
We don't really have a scale up, scale down, like an easy way to do it, because right now George has been manually provisioning the VMs, or at least telling his agent to.

##### **Chrism** [[00:04:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=279)]
Yeah.

##### **Chenyu** [[00:04:43](https://www.youtube.com/watch?v=_WGLFBECV8E&t=283)]
Anyway, we'll see about that. Yeah. Sounds good. Any comments on the load on the machines?

##### **Chrism** [[00:05:07](https://www.youtube.com/watch?v=_WGLFBECV8E&t=307)]
In terms of the temperature in there, it seems fine. We installed those new fans, and they move a lot of air. I've done a couple of things where I needed to work in there, and it seems like a reasonable temperature.

##### **Wozeparrot** [[00:05:24](https://www.youtube.com/watch?v=_WGLFBECV8E&t=324)]
At least Qwen and GLM Flash haven't been getting hit that much.

##### **Chrism** [[00:05:31](https://www.youtube.com/watch?v=_WGLFBECV8E&t=331)]
Yeah. Yeah. The other thing is that it's, well, it actually really started now, but it's going to rain a ton in San Diego. So we have to make sure the humidity in there is not going to spike.

##### **Wozeparrot** [[00:05:43](https://www.youtube.com/watch?v=_WGLFBECV8E&t=343)]
Environment control is back on, so it should keep exhaust on if the humidity spikes.

##### **Chrism** [[00:05:51](https://www.youtube.com/watch?v=_WGLFBECV8E&t=351)]
Wait, keep exhaust on? Well, so the exhaust is, like, even if the intakes are all off, the exhaust is so strong that it pulls in a ton of air.

##### **Wozeparrot** [[00:06:09](https://www.youtube.com/watch?v=_WGLFBECV8E&t=369)]
Basically, if humidity spikes in the room, you want to increase the temperature. It does that by turning the intakes off.

##### **Chrism** [[00:06:14](https://www.youtube.com/watch?v=_WGLFBECV8E&t=374)]
I have a feeling that the intakes basically do nothing because the exhaust is so strong, but I don't really know. I see. Yeah.

##### **Wozeparrot** [[00:06:25](https://www.youtube.com/watch?v=_WGLFBECV8E&t=385)]
We can monitor for a bit, then. Yeah.

##### **Chrism** [[00:06:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=388)]
Yeah. But anyway, worth keeping an eye on the humidity in there because of this storm.

##### **Chenyu** [[00:06:34](https://www.youtube.com/watch?v=_WGLFBECV8E&t=394)]
Okay. Do we have the account balance tracking? I don't see that in the dashboard.

##### **Wozeparrot** [[00:06:48](https://www.youtube.com/watch?v=_WGLFBECV8E&t=408)]
For the dashboard, we just track token usage. Each account has its own currency. If you use the admin CLI or the admin API, you can query each account's credit balance.

##### **Chenyu** [[00:07:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=425)]
I think we aren't really charging money now, but it's a good idea to show somewhere in the dashboard what that would translate to if we were charging. We can compare that with the token count or something, so we'll have a rough idea.

##### **Chrism** [[00:07:26](https://www.youtube.com/watch?v=_WGLFBECV8E&t=446)]
Yeah. Cool. Sounds good.

##### **Chenyu** [[00:07:32](https://www.youtube.com/watch?v=_WGLFBECV8E&t=452)]
Anything else for the token service?

##### **Wozeparrot** [[00:07:36](https://www.youtube.com/watch?v=_WGLFBECV8E&t=456)]
Nope. I think that's all. And then just to tie into benchmark CI, I hope this link works. So the issue with our current, after we took metrics private, we lost public stats for our benchmarks.

##### **Chenyu** [[00:07:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=474)]
Okay.

##### **Wozeparrot** [[00:07:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=474)]
I'm hoping this link works. It is not the same as the old one. The problem is Grafana doesn't allow you to have publicly shared dashboards with variables. Okay. So this is just a hard-coded version of the old one that should be publicly accessible.

##### **Chenyu** [[00:08:13](https://www.youtube.com/watch?v=_WGLFBECV8E&t=493)]
I see. I'm scrolling through this, and the USB GPU openpilot Big Driving Supercombo says, "Values must be in ascending order."

##### **Chrism** [[00:08:26](https://www.youtube.com/watch?v=_WGLFBECV8E&t=506)]
Yeah, I see. I think that happens when there's a race between the benchmark updating and Grafana querying the database.

##### **Chenyu** [[00:08:34](https://www.youtube.com/watch?v=_WGLFBECV8E&t=514)]
Oh, so I just wait? It doesn't matter?

##### **Wozeparrot** [[00:08:46](https://www.youtube.com/watch?v=_WGLFBECV8E&t=526)]
I'm not entirely sure. Yeah, it might be fixed.

##### **Chrism** [[00:08:49](https://www.youtube.com/watch?v=_WGLFBECV8E&t=529)]
I've seen that happen before and then it just goes away.

##### **Chenyu** [[00:08:55](https://www.youtube.com/watch?v=_WGLFBECV8E&t=535)]
If I change this from the last seven days to the last two days, a lot of it says "Values must be in ascending order."

##### **Wozeparrot** [[00:09:07](https://www.youtube.com/watch?v=_WGLFBECV8E&t=547)]
So that just means very few people ran benchmarks in the last few days that ran?

##### **Chrism** [[00:09:16](https://www.youtube.com/watch?v=_WGLFBECV8E&t=556)]
Wait, surely not.

##### **Chenyu** [[00:09:18](https://www.youtube.com/watch?v=_WGLFBECV8E&t=558)]
Surely we have tons of benchmarks.

##### **Chrism** [[00:09:21](https://www.youtube.com/watch?v=_WGLFBECV8E&t=561)]
Also, why would some of them work and not all of them? Because those ones ran? I don't think that makes sense.

##### **Wozeparrot** [[00:09:34](https://www.youtube.com/watch?v=_WGLFBECV8E&t=574)]
I actually don't know why this one because if you put on seven days, the first one has something from an hour ago, but then you put on two days and then it disappears.

##### **Chenyu** [[00:09:41](https://www.youtube.com/watch?v=_WGLFBECV8E&t=581)]
Yeah, I don't know if this is...

##### **Wozeparrot** [[00:09:43](https://www.youtube.com/watch?v=_WGLFBECV8E&t=583)]
I think this happens on the normal one too.

##### **Chenyu** [[00:09:44](https://www.youtube.com/watch?v=_WGLFBECV8E&t=584)]
Yes, and I'm always very confused because... Okay,

##### **Wozeparrot** [[00:09:48](https://www.youtube.com/watch?v=_WGLFBECV8E&t=588)]
well, I don't know why that happens. Yeah, okay.

##### **Chenyu** [[00:09:52](https://www.youtube.com/watch?v=_WGLFBECV8E&t=592)]
Can we look into it? Yeah, please take a look and poke around some settings, and make sure it's good or at least find a reason why it's not working.

##### **Chrism** [[00:10:03](https://www.youtube.com/watch?v=_WGLFBECV8E&t=603)]
It should work.

##### **Chenyu** [[00:10:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=605)]
Okay, sounds good. Okay. So next is most of the benchmarks would be under three minutes and run on all PRs?

##### **Chrism** [[00:10:17](https://www.youtube.com/watch?v=_WGLFBECV8E&t=617)]
Yeah. Yeah, I'm happy to work on this.

##### **Chenyu** [[00:10:22](https://www.youtube.com/watch?v=_WGLFBECV8E&t=622)]
Yeah. So, sorry? You go first.

##### **Chrism** [[00:10:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=628)]
Okay, yeah. So, I mean, most is not particularly well defined. But I think I'm probably going to hold off on the Macs and comma devices for now just because of the way that we... The way that our sort of security stuff works in terms of like not having random people run stuff on our stuff means that we want to have everything be in VMs.

##### **Chrism** [[00:10:55](https://www.youtube.com/watch?v=_WGLFBECV8E&t=655)]
The comma devices are not going to be in VMs for probably a very long time, if ever. And there are various reasons why we probably don't want the Macs to be in VMs.

##### **Chrism** [[00:11:09](https://www.youtube.com/watch?v=_WGLFBECV8E&t=669)]
The other stuff is definitely worth doing. I want to switch everything over to the new stateless VM system I've been working on, where everything is PXE-booted and nice and fast.

##### **Chrism** [[00:11:24](https://www.youtube.com/watch?v=_WGLFBECV8E&t=684)]
And that'll probably make running it on all the CI much nicer. I've noticed right now they're... Like when you merge into master, there's kind of a long queue. And I think I can fix a lot of that.

##### **Chenyu** [[00:11:36](https://www.youtube.com/watch?v=_WGLFBECV8E&t=696)]
I see. I think the thinking on like what we should prioritize... I know you just say it's more difficult. But if we can only pick a subset, we should think about those LLM serving and comma.

##### **Chenyu** [[00:11:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=714)]
Maybe what we have is already a good enough proxy, and not that many people would do anything that touches comma that doesn't break the existing read-image test. So maybe focus on the LLM serving and slop kernel benchmarks.

##### **Chrism** [[00:12:23](https://www.youtube.com/watch?v=_WGLFBECV8E&t=743)]
Yeah, for sure. Yeah, those make a lot of sense. I'll think about the comma stuff a little bit more. OK.

##### **Chenyu** [[00:12:35](https://www.youtube.com/watch?v=_WGLFBECV8E&t=755)]
There's a case to be made for not doing BEAM search in the benchmarks, or doing less of it, since we're moving more toward slop kernels and away from BEAM search.

##### **Chrism** [[00:12:53](https://www.youtube.com/watch?v=_WGLFBECV8E&t=773)]
Yeah, that makes sense. Yeah. And... OK.

##### **Chenyu** [[00:13:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=785)]
Yeah. I certainly feel, I don't know, except today, just now, the past few days has been pretty smooth in terms of the CI.

##### **Chrism** [[00:13:16](https://www.youtube.com/watch?v=_WGLFBECV8E&t=796)]
Sorry about the last hour. I switched a whole bunch of stuff and expected it to work, and it did not work. I will fix that right after this meeting.

##### **Chenyu** [[00:13:25](https://www.youtube.com/watch?v=_WGLFBECV8E&t=805)]
Sounds good.

##### **Chrism** [[00:13:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=808)]
I'm slowly switching everything over to this new non-Incus VM host, and I think everything seems a lot more stable after that.

##### **Chenyu** [[00:13:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=819)]
Great. Good. Good. OK. Next is compile. Compile will mean compile. I think Nimlgen is working on this.

##### **Nimlgen** [[00:13:55](https://www.youtube.com/watch?v=_WGLFBECV8E&t=835)]
Yeah. So compile does mean compile now. I think I've moved all the device opening out of HCQ compilation and reshuffled the passes a bit. I still have some cleanups to apply on top of that. For SCACHE, we currently have two caches, so I'll remove the second one.

##### **Nimlgen** [[00:14:25](https://www.youtube.com/watch?v=_WGLFBECV8E&t=865)]
So that should work. We're close. And I think LLM startup is also for me.

##### **Chrism** [[00:14:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=879)]
OK. Sure.

##### **Nimlgen** [[00:14:44](https://www.youtube.com/watch?v=_WGLFBECV8E&t=884)]
I'll work on that. I think it's related to compile and to SCACHE too.

##### **Chenyu** [[00:14:53](https://www.youtube.com/watch?v=_WGLFBECV8E&t=893)]
Any comments on the thing George had Neon write that made AMD faster using the PM4 thing?

##### **Nimlgen** [[00:15:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=905)]
Yeah. That was cool. That's merged.

##### **Chenyu** [[00:15:08](https://www.youtube.com/watch?v=_WGLFBECV8E&t=908)]
Great. I saw that the tinybox startup time got a lot lower. Did you do that, or is it just because we changed machines?

##### **Nimlgen** [[00:15:27](https://www.youtube.com/watch?v=_WGLFBECV8E&t=927)]
I'm not sure. I can take a look into that. Yeah. I think everything should be faster because of the compile.

##### **Chrism** [[00:15:41](https://www.youtube.com/watch?v=_WGLFBECV8E&t=941)]
The commit where it changes is "fix store hazard," so I'm pretty sure that's me changing the other VMs.

##### **Chenyu** [[00:15:58](https://www.youtube.com/watch?v=_WGLFBECV8E&t=958)]
And how about SCACHE and JIT?

##### **Nimlgen** [[00:16:04](https://www.youtube.com/watch?v=_WGLFBECV8E&t=964)]
SCACHE is probably the next cleanup I'll do. As I said, we have two caches right now, so I'll unify them. JIT is still a bit like the old style right now, so I'll probably clean that up more.

##### **Chenyu** [[00:16:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=988)]
Ooh. Sounds good.

##### **Chrism** [[00:16:31](https://www.youtube.com/watch?v=_WGLFBECV8E&t=991)]
All this stuff would be better for comma because of the way they save the pickle. They just pickle a JIT object. If we need to change how that works, I'm happy to look into it and talk to them about what makes more sense as an API. I think they're fine with not just pickling an object and instead having the safetensors-type format we talked about.

##### **Nimlgen** [[00:16:58](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1018)]
Yeah, I see. Yeah.

##### **Chrism** [[00:17:03](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1023)]
If that's helpful for anything that you are working on, let me know, and I will talk to them about that and what features are important for them for their API.

##### **Nimlgen** [[00:17:14](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1034)]
When I'm close to the refactor in JIT, I'll write something about that.

##### **Chenyu** [[00:17:23](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1043)]
Okay. Also, do we track LLM startup time anywhere?

##### **Chrism** [[00:17:33](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1053)]
Probably not. I don't know.

##### **Wozeparrot** [[00:17:36](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1056)]
We currently don't. We also don't currently track prefill tokens per second.

##### **Chenyu** [[00:17:45](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1065)]
Okay. Can we add those? It should be great. Yeah. Specifically for the five second thing, since that was something we wanted to do, we probably want to track it now to see where we are and where it will be. I think prefill and decode is just some standard thing that we always want to track.

##### **Chrism** [[00:18:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1085)]
Yeah. I think the reason that we haven't done this for so long is because the extra/bench_log is super annoying. Maybe we should make the API a little nicer, and it'll be much easier to benchmark things. Yeah.

##### **Chenyu** [[00:18:19](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1099)]
You don't like having a weird flag and a context?

##### **Chrism** [[00:18:24](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1104)]
I don't like the fact that you can only log one thing per [unclear].

##### **Chenyu** [[00:18:31](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1111)]
It's very weird. It's event-based, but in this case you need to have a close event or something. OK.

##### **Wozeparrot** [[00:18:43](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1123)]
Anyway. Yeah.

##### **Chenyu** [[00:18:45](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1125)]
At least when someone starts working on this, we want to know where we are.

##### **Chrism** [[00:18:51](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1131)]
Yeah, how that's trending.

##### **Chenyu** [[00:18:59](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1139)]
OK. Anything else?

##### **Nimlgen** [[00:19:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1145)]
No, I think that's it for me. Yeah.

##### **Chenyu** [[00:19:09](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1149)]
Okay, great. New rangeify. I see the author is here. How do I add someone to talk?

##### **Chrism** [[00:19:30](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1170)]
There's a speaker role. I think maybe you can give them that.

##### **Chenyu** [[00:19:41](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1181)]
All right, you have the speaker role. You might need to exit and re-enter.

##### **Chenyu** [[00:20:08](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1208)]
We'll give him 20 seconds. Hello, can you speak?

##### **Chenyu** [[00:20:23](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1223)]
He's typing.

##### **Chrism** [[00:20:27](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1227)]
It says microphone access denied.

##### **Chenyu** [[00:20:40](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1240)]
I gave you the speaker role. You can just type here. We can figure this out next meeting if you're interested. So that is for rangeify change. And I count at least five independent concepts in that PR. So there's no way we just merge it in one go.

##### **Chenyu** [[00:21:08](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1268)]
The idea is good. So we certainly want that. I merged probably, I don't know, 10%, 20% of that. So the idea is these independent concepts should be split out and each one either a cleanup with no kernel change or if it's a behavior change, then justify such behavior change with some tests. I think that's the way to go. And just let me know if you need any help.

##### **Chenyu** [[00:21:50](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1310)]
But...

##### **Chenyu** [[00:22:17](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1337)]
Yeah, I mean... Seems fine. I'll check this specific one again tomorrow. I think it's correct, desirable, and independent.

##### **Chenyu** [[00:22:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1359)]
So, yes. I think this is just generally true for any external contributor. If I open this and the first line just doesn't make sense... I sometimes add bad TODOs too. So just justify the things from first principles, make it understandable if it's a behavior change, add a test. Or justify why you think it doesn't need a test. Think like a maintainer, as George always said. And make it such that maintainers can just click merge, increase the chances for something to get merged.

##### **Chenyu** [[00:23:30](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1410)]
Specifically for rangeify, we certainly want the idea. But there are some regressions that weren't addressed in the PR itself. That's the main reason we want to split it into the cleanup part and the behavior- or kernel-changing parts that we need to justify.

##### **Chrism** [[00:24:04](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1444)]
Yeah. Also,

##### **Chenyu** [[00:24:06](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1446)]
AI is very good at things like this. They will just fuzz everything we test, and things like that. I'll leave this to you. I'll probably merge it tomorrow with fresh eyes. But that looks like a good scope of change to me.

##### **Chenyu** [[00:24:36](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1476)]
Speaking of TODOs, I just had AI read all the bad TODOs and delete a lot of them. They're either outdated or things that people added a year ago and never adjusted. Since a lot of external contributors will just have their AI look for TODOs, it's probably better to remove those. If you added TODOs that aren't important anymore, feel free to remove those too.

##### **Chrism** [[00:25:11](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1511)]
Yeah.

##### **Chenyu** [[00:25:12](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1512)]
And I'm also doing some other cleanups for the symbolic rules, for multi, for the functions. General stuff. That's pretty much it for this item. Next, I think, is B1TG. How are Inkling and DeepSeek Flash looking?

##### **Chenyu** [[00:25:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1554)]
Merge Inkling to mini. Okay. [unclear] support and prefill/decode. Yeah, sounds good. Maybe coordinate with Wozeparrot so we have metrics for these as we go and can track them. And we probably want to add some of the... What's the plan to add MI300X machines to CI? Is that a plan?

##### **Chrism** [[00:26:23](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1583)]
I think that's going to wait until we have our MI300 machines built.

##### **Chenyu** [[00:26:38](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1598)]
Yeah, that makes sense. Let's start with the ones we're currently running or plan to run on the 7900.

##### **Chenyu** [[00:26:52](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1612)]
Cool. Next is x86 and the assembly.

##### **Qazalin** [[00:27:08](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1628)]
So I've been working on getting the x86 backend to match the emulator. This week, I'm just going to work on fixing a register allocator. Currently, we want the register allocation to be just rewriting ALLOCs. It's doing some x86-specific stuff, which makes it hard to extend to other backends like RDNA. We tried last week to have Kimi write a Qualcomm backend, a Qualcomm emulator, sorry. It passes all the tests, and same with x86. The goal is to have extensible infrastructure for both emulators and assembly backends.

##### **Qazalin** [[00:28:00](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1680)]
So it's easy for agents to write the implementation of the instructions. An assembly backend and an emulator are two sides of the same problem. The emulator has the implementation of each instruction, and the assembly backend takes a UOp graph and specializes it to that backend.

##### **Qazalin** [[00:28:29](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1709)]
So my focus is just going to be cleaning up those parts. This week, I'm hoping to finish register allocation. And then next week I'll work on the emulators.

##### **Chenyu** [[00:28:47](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1727)]
It sounds good. So you know what George meant here by a clear framework and things like that?

##### **Qazalin** [[00:29:05](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1745)]
Well, George started using VIS=2 with Neon. Neon seems to be doing some VIS=2 stuff. I'm going to pick some VIS=2 bugs too and have an LLM start finding those bugs.

##### **Qazalin** [[00:29:23](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1763)]
But we want to close the loop on this. [unclear]

##### **Qazalin** [[00:29:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1779)]
There are a bunch of open PRs about the emulator. All of them look like AI and I don't really want to read them because they're wrong. So I don't know if it's okay.

##### **Chenyu** [[00:29:54](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1794)]
You can make a decision to either read them or close them. But probably not let them stay open. Or you can close them.

##### **Qazalin** [[00:30:10](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1810)]
Yeah. Most of them are just like point your agent at it. I see a bunch of first-time contributors.

##### **Chenyu** [[00:30:21](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1821)]
I'd say give each one like 20 seconds. If the vibe is off, just close it, especially for first-time contributors. And Raine is not here, but he has this...

##### **Qazalin** [[00:30:37](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1837)]
Raine is here. All right. You have this PR on removing RANGE from renderers. I can't click merge on that right now because it removes RANGE from C-style backends, which we really don't want. You can read the code and the RANGE version looks so much better than the BACKEDGE version. I think we only want to remove it from assembly-like backends like LLVM, PTX, NIR, x86. Keep it for C-style. Also, I haven't had Astra review the codegen part yet, but your function for converting to BACKEDGE is kind of complicated. Whatever you can simplify there would be nice.

##### **Raine** [[00:31:33](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1893)]
Yeah, [unclear] RANGE.

##### **Qazalin** [[00:31:45](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1905)]
I don't know how many bugs this thing has. Yeah, so just to give a background on this. Assembly backends don't really have like a for loop, like for i equals zero i less than three i plus plus. In assembly backends, everything is a BACKEDGE and a while loop. Currently we have some complexity in both assembly and LLVM IR renderers to handle a bounded RANGE. We want to move that earlier in codegen and transform all the RANGEs into BACKEDGEs so it's easier to render. But this isn't urgent. Take your time.

##### **Qazalin** [[00:32:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1959)]
That should be all for me.

##### **Chenyu** [[00:32:46](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1966)]
I'm trying to read this.

##### **Qazalin** [[00:32:52](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1972)]
I don't know how to read that either yet.

##### **Chenyu** [[00:32:55](https://www.youtube.com/watch?v=_WGLFBECV8E&t=1975)]
I mean, I see replacement, and you know I hate a dictionary from one UOp to another UOp. That already is not a good sign. Okay. Sounds good. Next is release. I think we can discuss this next week, since slopkernels is in master. So we just want... I don't know what's best. `python -m slopkernels`? Wozeparrot, any idea?

##### **Wozeparrot** [[00:33:34](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2014)]
I haven't really looked into it. I think we just need to modify the GitHub Actions release workflow to also generate slopkernels.

##### **Chenyu** [[00:33:48](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2028)]
Okay. Can you look into this?

##### **Wozeparrot** [[00:33:55](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2035)]
Yeah.

##### **Chenyu** [[00:34:18](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2058)]
I think another thing is general tinygrad cleanup and speed. I think we removed a lot more tests and tried to speed things up. Regular CI is pretty good now. Just keep this in mind when we add stuff. We don't currently enforce this very tightly. And we will probably consider doing more of that when maybe next week when we can discuss about this. Okay.

##### **Chrism** [[00:34:57](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2097)]
For non-collaborators, CI is much slower because it doesn't run on our hardware. But we could just have a little if statement that determines the timeout.

##### **Chenyu** [[00:35:15](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2115)]
If something regresses in their CI, that's running on GitHub, and we'll only know after we merge into master.

##### **Chrism** [[00:35:29](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2129)]
No, we won't even know when we merge into master because master runs on our hardware. We'll only know once someone else opens a PR.

##### **Chenyu** [[00:35:35](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2135)]
I'm thinking about the case where an external contributor's change regresses on our hardware, but we can't tell while reviewing it.

##### **Chrism** [[00:35:47](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2147)]
Right. You're right. You're right.

##### **Chenyu** [[00:35:49](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2149)]
Uh, yeah, I think it's not a big deal for now. So. I'm fine going by feel here, because the ultimate goal is how fast the project and development can move. For now, benchmarks are a lot slower than regular CI. I'd focus more on removing tests. Especially now it's clearer how we want to run our LLM service, we can remove some of the BEAM tests, the slow ones, or repeated ones. I think that's more important.

##### **Chenyu** [[00:36:42](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2202)]
I was interested in adding back scheduling process replay because that's something I want.

##### **Qazalin** [[00:36:59](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2219)]
The schedule graph is big.

##### **Chrism** [[00:37:02](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2222)]
It takes a long time to pickle.

##### **Chenyu** [[00:37:10](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2230)]
I'll look into this. I really want this. It's just nice. Okay, I'll think about it. I measured process replay for kernels and Z3, which we run with CHECK_OOB in CI. Both of these have less than about 5% overhead, so I think it's pretty nice.

##### **Chrism** [[00:37:40](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2260)]
It makes you wonder if we should capture process replay when we run master and store it somewhere, so we don't have to capture it twice.

##### **Chenyu** [[00:37:52](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2272)]
Uh, yeah. Then it's saving a state. Yeah. It's a little more efficient, but then there's one more thing to manage. If you're interested, feel free.

##### **Chrism** [[00:38:00](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2280)]
I'll think about that a little bit.

##### **Chenyu** [[00:38:07](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2287)]
Uh, okay. Great. Another thing: manage the pull requests so they don't grow into a third page again. Maybe we can close some of the older changes or review them, give them a vibe check.

##### **Chrism** [[00:38:28](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2308)]
I'll do some more tomorrow. Okay.

##### **Chenyu** [[00:38:44](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2324)]
I don't believe we have anything for bounties. Did we merge the Ocelot change, or give up on it?

##### **Chrism** [[00:38:51](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2331)]
I think, I think George did. Oh, that's merged. I don't know if George merged it or did it himself, but the Ocelot change is done.

##### **Chenyu** [[00:39:10](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2350)]
No, it's here. This is the change, right? Right.

##### **Unidentified speaker** [[00:39:21](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2361)]
Yeah. Yeah.

##### **Chenyu** [[00:39:26](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2366)]
I don't know. I don't care too much. Now we have a real machine.

##### **Chrism** [[00:39:39](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2379)]
Yeah. I mean, this was merged.

##### **Chenyu** [[00:39:45](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2385)]
Oh, so we should close the other one.

##### **Chrism** [[00:39:49](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2389)]
So, yeah, I think we should close the other one. Yeah. Yeah.

##### **Chenyu** [[00:40:04](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2404)]
Okay. So we should just close the other one, right?

##### **Chrism** [[00:40:10](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2410)]
Wait, but now I can't find where the, where that was merged, but I'm pretty sure. I mean, I'm pretty sure it was because it must've been merged.

##### **Chenyu** [[00:40:17](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2417)]
I leave this to you.

##### **Chrism** [[00:40:19](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2419)]
I'm almost certain it was merged. I just can't find it.

##### **Chenyu** [[00:40:24](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2424)]
I'll leave this to you. And for everyone, think more about cleanup. Polish everything. Think about how to make development faster, either by making the tooling faster or making your AI work with it faster.

##### **Chenyu** [[00:40:44](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2444)]
We're heading toward a polished release, so think about that. And we have a lot of old TODOs and stale stuff. Try to remove as many as possible, because I think there are tons of those.

##### **Chenyu** [[00:41:03](https://www.youtube.com/watch?v=_WGLFBECV8E&t=2463)]
So that's I think next week we will just go through the same thing again and hopefully everything will be on track. And that's what I have for this meeting. I guess that's it. So see you next week. Bye bye.
