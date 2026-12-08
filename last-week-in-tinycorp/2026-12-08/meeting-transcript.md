# 2026-12-08 Meeting

### Meeting Agenda

**Time:** new meeting #49, 12/8 12pm Hong Kong time
- token service
- most of benchmarks CI will be under 3 minutes and run on all PRs
- compile will mean compile, and SCACHE=2 will make everything very fast to start up (should be default for release)
- llm startup time will be under 5 seconds for most LLMs once cache is warm
- new rangeify will be merged along with similar simplifications
- inkling/deepseek flash will be well supported
- qualcomm + x86 emulators merged in clear framework, x86 backend is clean and matches the emulator
- release done with slopkernels included as UIR; generate with `python -m slopkernels`


### Audio

[Youtube Link](https://www.youtube.com/watch?v=QMxiZWzRrcI)

### Highlights

- **[Token Service](#wozeparrot-000013)**: Token service seems stable, with a new dashboard credit view (staff accounts are set to $0) and support for model-specific credits.
- **[Credits and Scaling](#wozeparrot-000241)**: A wave of additional user credits is expected; instead of autoscaling, the team will watch usage and keep adding new machines easy.
- **[Tinybox Shipping](#wozeparrot-000452)**: Tinyboxes should be shipping again after a provisioning blocker, with each box stress tested for a couple of hours.
- **[Benchmark CI](#chrism-000728)**: Benchmarks moved to run on PRs take under 3 minutes; Mac, comma device, and NVIDIA benchmarks still don't run on PRs.
- **[Prefill Performance](#chrism-001024)**: Disabling JITBEAM hurt prefill performance, likely due to slow FP16 matmuls without a slop kernel; one may be added.
- **[CI Speedup](#chenyu-001301)**: CI now runs in under 3 minutes without process replay (maybe another minute with it), with Mac currently the slowest.
- **[CI Infrastructure](#chrism-001449)**: CI moved to a more stateless system with slightly faster VM creation.
- **[Compile and Startup Time](#nimlgen-001733)**: `SCACHE=2` now works but isn't the default pending memory profiling; Qwen starts in about 6.7 seconds, with a goal of under 5.
- **[New Rangeify](#13perrius-002421)**: About five benchmark cases show real regressions, some from a change in buffer counting; next steps are a rebase, benchmarks, review, and merge.
- **[Inkling Support](#chenyu-003328)**: B1TG's update: fixed CDNA slop kernel bugs and added D-Spark support for Inkling, with more speedups planned this week.
- **[x86 Backend and Emulator](#qazalin-003400)**: The CPU emulator passes all tests (some skips remain) and will hopefully merge this week; register allocation cleanup continues.
- **[Release](#wozeparrot-004213)**: The slopkernels PR needs merging before the release is tagged, targeted for next week; package size is up about 300 KB to 3.3 MB.
- **[comma Update](#chrism-004351)**: comma seems happy but is reluctant to ship slop kernels and has higher priorities than model speedups.

### Transcript
##### **Chenyu** [[00:00:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=0)]
I think we can get started. So same list as last week. I think we just go through this and see where things are and we can start with token service.

##### **Wozeparrot** [[00:00:13](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=13)]
Yeah, it seems to be stable. I added a credit view to the dashboard, so you can see the total credits. Right now it only shows credits from actual paying accounts. For staff accounts, it sets everything to $0, so those aren't tracked in credit usage.

##### **Chenyu** [[00:00:35](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=35)]
This is token router.

##### **Wozeparrot** [[00:00:37](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=37)]
Yes.

##### **Chenyu** [[00:00:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=40)]
Okay, credits. Oh, we only have one user. I guess two users, but one has an empty account.

##### **Wozeparrot** [[00:01:01](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=61)]
I'm not sure why their account is empty, because if you change it to seven days, it has it. I need to look into that. And you can now give model-specific credits to users.

##### **Chenyu** [[00:01:21](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=81)]
Oh, okay. This says seven days, but the filter is last one hour.

##### **Chenyu** [[00:01:39](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=99)]
So if I actually click last seven days, the account will show, like [unclear].

##### **Chrism** [[00:01:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=108)]
Oh, okay.

##### **Chenyu** [[00:01:51](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=111)]
Okay, I have no idea what's happening. Oh, okay, the dashboard updated. Interesting. It shows now. Okay, cool.

##### **Wozeparrot** [[00:02:07](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=127)]
Yep, you can also give model-specific credits if we want to give someone access to Kimi.

##### **Chenyu** [[00:02:17](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=137)]
So we have model-specific credit and a generic credit. Is that how it works?

##### **Wozeparrot** [[00:02:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=144)]
Yes.

##### **Chenyu** [[00:02:27](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=147)]
So we can do that. Okay. Are we ready to enroll more users?

##### **Chrism** [[00:02:33](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=153)]
If we do that, we should probably also give the people who already signed up some more credits, because presumably they've all run out, which is why no one is using it.

##### **Wozeparrot** [[00:02:41](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=161)]
Yeah, I think we'll do a wave of giving people more credits. We still don't really have a scale-up/down strategy.

##### **Chrism** [[00:02:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=175)]
The setup was pretty simple. I don't know if you want to autoscale. I think it's kind of annoying.

##### **Wozeparrot** [[00:03:10](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=190)]
I don't think we'll hit the usage that we need for auto-scale, so I think just watching it for now is fine and just have something that's easy enough to run to scale up a new machine.

##### **Chrism** [[00:03:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=204)]
I can look into snapshotting a VM and then just making a copy of that, if you think that's useful.

##### **Chenyu** [[00:03:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=220)]
Okay, anyway, I think this looks good. I don't know what George wants to do with this service. I feel like what's missing is maybe a view or a query somewhere for how many users there are and what their total credits are, something like that.

##### **Wozeparrot** [[00:03:57](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=237)]
Oh, yeah.

##### **Chenyu** [[00:04:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=240)]
Yeah, because I imagine someone will do some user management, and that will be the view they want to query into.

##### **Wozeparrot** [[00:04:08](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=248)]
Yeah. But that wouldn't be on the metrics side. We'd want an admin panel for that.

##### **Chenyu** [[00:04:17](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=257)]
Yeah, either an admin panel or, I don't know if this is documented, some way for AI to query it or something.

##### **Wozeparrot** [[00:04:28](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=268)]
Yeah, there's a command line interface that you can query with an agent. That's kind of the current way I've been doing it.

##### **Chenyu** [[00:04:36](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=276)]
I see.

##### **Wozeparrot** [[00:04:37](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=277)]
But it would be nice to have an admin API and a nice dashboard.

##### **Chenyu** [[00:04:43](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=283)]
Yeah, given that you are most likely the person who will be managing this, you can pick whichever works. Okay.

##### **Wozeparrot** [[00:04:52](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=292)]
Sounds good. The other stuff I've been doing this week: tinyboxes should be shipping again.

##### **Chenyu** [[00:05:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=300)]
Oh, what was blocking? Provision?

##### **Wozeparrot** [[00:05:02](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=302)]
Provisioning.

##### **Chrism** [[00:05:04](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=304)]
Yeah, my understanding is that two, or I don't know. I saw two go downstairs today.

##### **Wozeparrot** [[00:05:10](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=310)]
Yeah, two should be shipping, and then we'll be faster as well. We have significantly more.

##### **Chenyu** [[00:05:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=318)]
What tests do we currently run for the provisioned box?

##### **Wozeparrot** [[00:05:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=326)]
We just stress the GPUs and the GPU links. We stress everything.

##### **Chenyu** [[00:05:35](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=335)]
I see.

##### **Wozeparrot** [[00:05:36](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=336)]
For a couple of hours.

##### **Chenyu** [[00:05:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=340)]
So new boxes should be shipping, and we'll have this service running. Oh, tokens by account. I see. Yep, cool.

##### **Chenyu** [[00:06:01](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=361)]
Yeah, I mean the admin view would be nice if we want to just top up credits for the existing users or something.

##### **Chrism** [[00:06:11](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=371)]
Okay.

##### **Chenyu** [[00:06:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=372)]
Okay, I'll leave that to you. If you want to top up the users' credits, I think it's probably fine. Because we say it looks fine, but again, there's no user or no external users in the past week.

##### **Chenyu** [[00:06:34](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=394)]
Okay, anyway.

##### **Wozeparrot** [[00:06:36](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=396)]
The models that we host aren't that great.

##### **Chenyu** [[00:06:42](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=402)]
What do you mean?

##### **Wozeparrot** [[00:06:46](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=406)]
On the free account, it's just Qwen and GLM-5.3 Flash.

##### **Chrism** [[00:07:01](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=421)]
DeepSeek was a bit big.

##### **Chenyu** [[00:07:07](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=427)]
Okay, we can talk more about DeepSeek later. Anything else?

##### **Wozeparrot** [[00:07:17](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=437)]
Nope.

##### **Chenyu** [[00:07:19](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=439)]
Okay, moving on. Benchmark CI.

##### **Chrism** [[00:07:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=444)]
Yeah.

##### **Chenyu** [[00:07:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=446)]
Is it fast?

##### **Chrism** [[00:07:28](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=448)]
Well, some of it is running. Not all of it. But it's all under three minutes, the stuff that I moved at the very least. I guess I should go through the stuff I haven't moved. At least for now, I'm not going to move the Mac stuff because the isolation is kind of annoying to deal with. Similarly for the comma devices. We can look at those eventually.

##### **Chrism** [[00:07:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=475)]
If we think it's valuable, which it probably is, I'll look into moving the comma devices over so they can run on PRs too. But, yeah. So, the other things that still don't run... Um. I did not disable JITBEAM on NVIDIA because we don't have slop kernels for NVIDIA. It'd destroy our performance on those benchmarks. I could do that, but it was unclear to me whether that metric would be useful.

##### **Chrism** [[00:08:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=520)]
Performance on NVIDIA without BEAM. And again, I don't know how much we care about performance on NVIDIA. Anyway, so I left those not running on PRs. I don't know. I just kind of think about it. If you made a change that made everything else faster but made NVIDIA slower, would you really care? I feel like you might not. But, I don't know.

##### **Chenyu** [[00:09:09](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=549)]
Yeah, I'm looking at the stats. Some of the numbers dropped because we removed JITBEAM, I think.

##### **Chrism** [[00:09:22](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=562)]
Yes. So, yes. I hope these graphs aren't too confusing. I realize there's a lot of information there. I can split it up a little bit more if it's impossible to read.

##### **Chenyu** [[00:09:36](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=576)]
I don't know if this supports a tooltip or something to explain what AMD TG, AMD step wall, or AMD PF are.

##### **Chrism** [[00:09:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=588)]
I took the names that PyTorch uses. TG is token generation. It's also...

##### **Chenyu** [[00:09:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=595)]
tinygrad.

##### **Chrism** [[00:09:57](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=597)]
Okay, I'll make a tooltip that explains what that means. But yeah, those are the names they use. Step wall is just a holdover from the way we used to log stuff. That'll disappear once it scrolls outside the window. I just didn't want to delete all the old data.

##### **Chrism** [[00:10:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=624)]
We lost performance in prefill, or prompt processing, because there's no slop kernel for that. Specifically, I think the FP16 matmuls are slow without BEAM or slop kernels, so we may want to add that.

##### **Chrism** [[00:10:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=648)]
Previously, we weren't benchmarking prefill at all. At least we're tracking it now. If you want to get your performance back there, you can just enable JITBEAM. It's not like I disabled it entirely. Yeah. Yeah. But, anyway. Disabling JITBEAM makes it fast enough that you can run it on a PR and not be upset about it.

##### **Chenyu** [[00:11:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=672)]
That's good. Yeah. Three minutes. Under three minutes, pretty much.

##### **Chrism** [[00:11:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=678)]
Yeah, that was the goal. It's worth noting, I don't know how much people use this, but sometimes I find myself switching the ref to `update-benchmark` to see what the runs on that branch look like. Obviously, you still have to push to `update-benchmark` to see that, and I don't log the PR runs. Keep that in mind. If you want to see it on the graph, you might have to do that, or you might have to just compare in your head.

##### **Chrism** [[00:12:02](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=722)]
The other stuff I added was the PCI tests. Those run pretty fast. They're tests, so it seems like the sort of thing you definitely want to have running in a PR. I think I added the USB GPU stuff. I don't think the interface is that great. It might be nice if we added a comment to the PR saying, "Hey, performance changed by more than some percentage. You might want to know it changed significantly." I thought I'd think about that if it seems useful.

##### **Chrism** [[00:12:44](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=764)]
And then the one other thing... There's one other one I added as well. We'll look into making the other stuff faster so we can run more of it. Oh, it was MLPerf. I also added MLPerf.

##### **Chenyu** [[00:13:01](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=781)]
Yeah. I see. Speaking of CI, I also tried to speed it up and remove some tests. I think it now runs in under three minutes overall without process replay. With process replay, maybe another minute.

##### **Chenyu** [[00:13:27](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=807)]
I think Mac is currently the slowest one.

##### **Chrism** [[00:13:31](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=811)]
Mac is frustrating because at certain times of day it's fast, and at certain times of day it's slow.

##### **Chenyu** [[00:13:37](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=817)]
Yeah.

##### **Chrism** [[00:13:38](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=818)]
It's just dependent on GitHub because it runs on GitHub. We could run that ourselves. In fact, in Gitea right now, we run that ourselves. We might be comparatively short on runners, so I could test it out and see if it's okay and isn't stalling too long for jobs.

##### **Chenyu** [[00:14:02](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=842)]
Because now you also need to run the benchmark stuff.

##### **Chrism** [[00:14:09](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=849)]
The benchmark runners are different from the ones that run on Gitea right now. The benchmark runners don't run in VMs, but the normal CI runners are VMs.

##### **Chenyu** [[00:14:22](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=862)]
Oh, okay. Overall, I think the other CI jobs are around three minutes. At least for me, that's noticeably faster.

##### **Chrism** [[00:14:43](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=883)]
Yeah. Yeah, for sure. Let's make sure we don't add anything that regresses that significantly.

##### **Chenyu** [[00:14:47](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=887)]
Yeah.

##### **Chrism** [[00:14:49](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=889)]
Cool. The other stuff with CI: I switched everything over to our new, more stateless system. As an end user, hopefully you didn't notice anything, or if you did, hopefully it was that creating VMs is a little faster.

##### **Chrism** [[00:15:14](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=914)]
There's a little more work I want to do on making them faster, but I hope they're pretty fast now. The thing that dominates creation of GPU VMs is page faulting. You have to configure the IOMMU, and I think you have to fault in a whole bunch of stuff when you do that. That fundamentally takes a certain amount of time. If that dominates the time it takes to create the VM, that would be good. That would mean it's as fast as we can make it.

##### **Chrism** [[00:15:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=948)]
Obviously, if you experience any issues, let me know. I was messing around with the cache. I should be a little more careful, because I caused some issues earlier by caching things I shouldn't have cached.

##### **Chenyu** [[00:16:03](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=963)]
Yeah, nice work. In general, it certainly feels more stable.

##### **Chrism** [[00:16:10](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=970)]
Yeah, let me know if you experience issues. I was trying to add something to Grafana to show the time since a failure on master. It's kind of frustrating based on the metrics we have right now. Maybe I'll mess around with it a little more.

##### **Chrism** [[00:16:31](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=991)]
Yes.

##### **Chenyu** [[00:16:34](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=994)]
Okay, cool. Sounds good. Anything else?

##### **Chrism** [[00:16:39](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=999)]
I think that's it. Oh, one thing: I took two machines offline and wanted to make sure no one was upset about that. I took S2 and R6 offline. Next week, I may also need to take another machine offline because Igor wants to bring the MI300 box online, and we need somewhere to plug it in.

##### **Chenyu** [[00:17:08](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1028)]
Okay, sounds good. We'll talk about that next week. Next is compile, which is related to the thing George posted earlier about startup speed.

##### **Nimlgen** [[00:17:33](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1053)]
Yeah, so `SCACHE=2` now works. It's still not the default. I'm not really sure what we're going to do about thrashing and memory, because the UIR files for some models are quite big. We have a ton of them, and they may take up a decent amount of space.

##### **Nimlgen** [[00:18:14](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1094)]
I'll profile how bad that really is, but it works. For LLM startup time, with SCACHE, Qwen [unclear model version] takes about 6.7 seconds to start.

##### **Nimlgen** [[00:18:42](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1122)]
I'll add a benchmark to Grafana to see the progress. I'm still working on getting it under five seconds.

##### **Nimlgen** [[00:19:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1140)]
For the article George posted, I'm still looking into that. SCACHE also helps a lot there, but it's still not as good as what the author posted.

##### **Nimlgen** [[00:19:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1164)]
In short, it works. I'm not sure about memory or whether we want to make this the default. Probably we do. I'll profile that better. I'll add a benchmark, but it's way better now.

##### **Chenyu** [[00:20:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1200)]
Sounds good. Oh, so you merged my Metal barrier change. Earlier today I also made a change to CL. It was building a very big AFTER chain, which can be broken up.

##### **Chenyu** [[00:20:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1226)]
Do we have a lot of these random speedups or cleanups here, or are those just some leftovers?

##### **Nimlgen** [[00:20:44](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1244)]
I don't think we have much. Probably CL is the worst backend in terms of the implementation, but okay.

##### **Chenyu** [[00:20:57](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1257)]
Yeah. I was looking into that because it was one of the slower things in CI. By fixing that, I think it halved the CL time. That was quite nice.

##### **Chrism** [[00:21:11](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1271)]
Cool. Oh, they were asking about cross-compiling, whether they'd be able to run `compile_onnx.py` on a machine that doesn't have a USB GPU. The other thing they were wondering about was, if we plugged in a GPU over PCIe, could we then cross-compile for USB? If you did a BEAM search, it would be way faster on PCIe than USB.

##### **Nimlgen** [[00:21:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1308)]
I'll test that. Cross-compiling should work. You can set the target and call Tensor.compile. But I'll test the PCIe-to-USB thing.

##### **Chrism** [[00:22:04](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1324)]
The weird thing for comma is they want to compile on x86 workstations but run on the comma device, which is ARM. I don't know if that causes issues, but it does seem like an edge case.

##### **Chenyu** [[00:22:23](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1343)]
Okay. So that also covers the ARM startup time. Next is the new rangeify. I see the author is here. I don't know if you can talk this time. Hello?

##### **Chenyu** [[00:23:06](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1386)]
I merged some of the ideas in that change. I think the remaining issue is that there are some regressions in certain kernels. No, I can't hear you.

##### **Chenyu** [[00:23:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1406)]
I also don't see the green ring on your icon.

##### **Chenyu** [[00:23:51](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1431)]
And other simplifications. Yeah, I merged some of the stuff across different stacks.

##### **13Perrius** [[00:24:09](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1449)]
Can you hear me now?

##### **Chenyu** [[00:24:11](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1451)]
Yes.

##### **13Perrius** [[00:24:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1452)]
Oh, great. I think I was just using the wrong mic.

##### **Chenyu** [[00:24:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1458)]
Okay. Yeah.

##### **13Perrius** [[00:24:21](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1461)]
I can start with performance, the numbers from the benchmark CI run. I think about five cases are real regressions. Two or three of them are essentially due to the change in how buffers are counted. On master, PARAMs are unilaterally treated as buffers and included in the buffer count. My impression was that this was sort of accidental. In the PR, I'm excluding variables from the count. That seems to have significant consequences in a few cases. One example is the old MoE test for prefill. I confirmed that reverting to the old buffer count rule makes the schedule essentially identical to master for that test. I can do that, but I don't feel like there's a conceptual basis for doing it. It's empirically better in these particular cases, but I don't know if it generalizes. That's why I've been hesitant to do it.

##### **Chenyu** [[00:25:33](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1533)]
I've tried several ways to approach your diff. So the obvious one is, can we have the same idea and try to keep the generated kernel and schedule pretty much the same? And I don't think that's exactly doable. The next question is: if we know we have a regression, either in the generated code or in the scheduling, can we improve the layout or the scheduling? Is there a config or extension that can recover performance if we know something faster is possible?

##### **Chenyu** [[00:26:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1572)]
So I also tried that. I think a lot of these are probably fine. We can say it's close enough and the current master version isn't the best anyway. This is simpler, so we want it. Now if you rebase, I think your change will also run some of the benchmarks. As long as those are fine, I think we're...

##### **Chrism** [[00:26:46](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1606)]
It won't run the benchmarks because he's not a collaborator.

##### **Chenyu** [[00:26:50](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1610)]
I see. Okay, if you rebase, I'll run the benchmarks.

##### **13Perrius** [[00:26:57](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1617)]
Great, I see your point. The fusion rules are somewhat ad hoc. A symbolic shape doesn't intrinsically make the computation more costly. In some of these cases we were just fusing too aggressively, so you want to split the graph up a bit. Symbolics end up being a mechanism for doing this. But I don't think there's a rigorous reason to do it that way.

##### **Chenyu** [[00:27:33](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1653)]
For these, the immediate result of the fusion decision is one thing. But does the new rangeify support a more flexible way to specify what can and can't be fused? I think that's more important.

##### **13Perrius** [[00:27:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1675)]
There's already a `count_vars` argument that one of the functions used for fusion takes. I was initially using it because on the WebGPU backend you want to count variables as buffers. But you could pass true for that argument if you want to count variables on another backend. That would be one option that would fix these.

##### **Chenyu** [[00:28:30](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1710)]
Yeah. OK. I think we rebase this, I run the benchmarks, and we see if we regress anything real.

##### **Chenyu** [[00:28:50](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1730)]
If not, on your end see if you can still split anything else out. Otherwise I'll give it one last review and merge it.

##### **13Perrius** [[00:29:04](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1744)]
Sounds good. Just to talk about some of those non-core changes as well: I went through them this week and realized a good number were superfluous and could be dropped, either because of changes upstream or because there were simpler ways to do the same thing.

##### **13Perrius** [[00:29:28](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1768)]
One that was left was the SHRINK rule I moved to prepare, and I know you merged that. Of the two remaining, there's a rule I want to add to symbolic. It's been a bit tricky, so I want to sit with it. There's one other change that's trivial in terms of line count, but conceptually sort of thorny. It's the question of what to do with a STAGE with no argument. If STAGE means placing a UOp on a particular device and address space, then a STAGE with no argument is kind of vacuous. It's not really clear what that means. In the PR, STAGEs with no argument just get inlined away.

##### **13Perrius** [[00:30:29](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1829)]
For example, in the current definition of contiguous, the UOp gets wrapped in a bare STAGE. In the PR, I explicitly pass a device. That makes more sense to me, but I don't know if people would disagree.

##### **Chenyu** [[00:30:45](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1845)]
Oh. I don't believe people would feel strongly about anything related to rangeify. At least I don't know. I need to spend time to really think about it. You probably know better what's in this change than I do anyway.

##### **13Perrius** [[00:31:07](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1867)]
Yeah, that's fair. It's not a significant change in the codebase itself. It basically looks like tweaking contiguous, so I think it's probably fine.

##### **Chenyu** [[00:31:21](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1881)]
For these big UOp cleanups or design changes, we always think about what we can recover or revert versus what we should just merge and expect anyone who's blocked or annoyed to live with. When we merged rangeify last time and the time before, it was more "live with it." There were a lot of regressions. Part of this exercise is to correct some of those decisions we may have been forced to make back then.

##### **Chenyu** [[00:32:06](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1926)]
For something like what an empty STAGE means, as long as it's not a main or common case and you have a principled way to define it, we can live with it for now. If we later feel strongly because of a certain use, we can update it. That's on the flexible side. But the way we handle, push, or move ranges and define those things is more important to get right.

##### **Chenyu** [[00:32:52](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1972)]
That's generally my take. It's not the first big rewrite we've had in the stack and probably won't be the last. The direction and how we know we're going in the right direction are probably more important than any of these individual cases.

##### **Chenyu** [[00:33:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=1992)]
Okay, let's try this: you rebase it, I'll run the benchmarks, and see if you've got any cleanup you still want to do. I'll give it a big review. If everything looks good, we merge it.

##### **13Perrius** [[00:33:25](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2005)]
Good.

##### **Chenyu** [[00:33:28](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2008)]
Cool, sounds good. Yeah, I'm pretty excited about this one. Next is B1TG. Fixed some slop kernel bugs on CDNA, added [unclear] and D-Spark support for Inkling. We'll do more speedups this week. Okay, sounds good.

##### **Chenyu** [[00:33:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2035)]
Next is assembly.

##### **Qazalin** [[00:34:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2040)]
Last week I merged some register allocation cleanups. Also, the CPU emulator finally passes all the tests. The PR is on my Gitea. I'll go through it this week and hopefully get it merged.

##### **Qazalin** [[00:34:19](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2059)]
It's funny how the CPU stress-tested a lot of our codegen. When we lower every assembly instruction to a CALL UOp, some graphs get really big. Even the AMD emulator doesn't stress it this much. There are still some skips and some cases that get pathological. If there's any quadratic behavior, I want to fix that first. Runtime is fast. It's compile time that gets slow sometimes when we go back from assembly to UOps and regenerate the program for other backends. That's been my focus. I still haven't merged the register allocation cleanup. It's not where I'm happy with it yet, so I'm going to keep working on that.

##### **Qazalin** [[00:35:20](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2120)]
Mostly removing fragility from x86 and making it something we can build other assembly backends on.

##### **Qazalin** [[00:35:36](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2136)]
I'll also touch on Raine's PR. I posted this in the channel: we can't really add any more complexity, given that register allocation is already complex and hard to build on. I can't merge changes that add complexity, but I'm happy to look into anything that makes things simpler.

##### **Qazalin** [[00:36:08](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2168)]
By simpler, I mean going from how register allocation is done now, a huge LINEAR rewrite that builds a dictionary of UOps to UOps and looks at the instructions, to something much closer to the memory planner. It would just rename the ALLOCs and convert the virtual register assignments to real registers.

##### **Qazalin** [[00:36:38](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2198)]
I merged something today relating to this. More to come this week.

##### **Chenyu** [[00:36:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2215)]
What do you mean by fragility in x86?

##### **Qazalin** [[00:36:58](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2218)]
One of the things I fixed today was that the slots weren't unique. In studentgrad this is asserted, which is great.

##### **Qazalin** [[00:37:16](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2236)]
When you have a CALL scope, your slots should be unique, but they have an argument that breaks everything. You can have the same slot with different arguments or different dtypes, which makes it annoying to work with. This leads to bugs down the line. Everything I do right now, I tell Kimi to do my change and look at where it's struggling. Where it struggles is usually some fragile decision. It shouldn't be done that way.

##### **Qazalin** [[00:37:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2268)]
I tried running the emulator in studentgrad and figuring out what fails. That showed a lot of cases where we don't have explicit LOADs.

##### **Qazalin** [[00:38:04](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2284)]
I know you closed that PR about the explicit LOAD, but it's really bad in tinygrad because sometimes it works in C-style, or sorry, it doesn't work in C-style but works in LLVM. That was the case in a change I merged.

##### **Qazalin** [[00:38:24](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2304)]
It was funny when I switched the emulator to render in [unclear]. It turned out it was because of some LOAD.

##### **Qazalin** [[00:38:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2320)]
We have to write things...

##### **Chenyu** [[00:38:41](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2321)]
Yes, I still have my [unclear] of studentgrad in tinygrad, and some of it is hard to do.

##### **Qazalin** [[00:38:56](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2336)]
I think it's fixable if you just have explicit LOADs, but...

##### **Unidentified speaker** [[00:39:03](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2343)]
Yeah.

##### **Qazalin** [[00:39:08](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2348)]
If you change the renderer, it breaks.

##### **Chenyu** [[00:39:14](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2354)]
Yeah, going through the bugs and cleaning it up. Yeah, there are some of these. Another thing that I think is still not fully fixed: some of the simplification rules can drop effects. That's one. Some of the rules can drop shape, and that's a more annoying one. Because we have the implicit broadcasting. If WHERE simplifies to a branch that has less of the shape, the rewrite rules can change your shape. Annoying things happen from there.

##### **Chenyu** [[00:40:05](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2405)]
Speaking of speedups, if you want a speedup, you can try removing `tuplize`.

##### **Qazalin** [[00:40:15](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2415)]
You know, I'm scared of that. Every time I look at it.

##### **Chenyu** [[00:40:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2418)]
I only use it in two places. I tried a little bit today to remove it, because a lot of the speed issues are coming from that.

##### **Chenyu** [[00:40:32](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2432)]
I tried very hard to scan the codebase for any accidental quadratic complexity or any accidental complexity in the chain. I think that's the biggest one. The rest is pretty minimal.

##### **13Perrius** [[00:40:46](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2446)]
I think it's also one of the only two reasons we still need to increase the recursion limit. It's in rangeify right now, but I don't think it needs to be there.

##### **Qazalin** [[00:40:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2455)]
We'll be recursing in plenty more places. But yeah.

##### **Chenyu** [[00:41:02](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2462)]
I'll probably spend more time trying to remove it. I don't believe anyone loves it. We'll merge and try to do more of these speedups, but I think that's a really important one.

##### **Chenyu** [[00:41:19](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2479)]
OK.

##### **Qazalin** [[00:41:21](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2481)]
Once we remove `tuplize` and call simplify less, everything will just be sunshine and rainbows.

##### **Chenyu** [[00:41:30](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2490)]
Yeah.

##### **Chenyu** [[00:41:37](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2497)]
There are just some tricky places where we need cheaper canonicalization. Now it's kind of ad hoc. When things are different from what they should be, people just call some version of simplify. That's the annoying part. OK, sounds good. Anything else?

##### **Qazalin** [[00:42:03](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2523)]
That's all.

##### **Chenyu** [[00:42:07](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2527)]
Okay, release. How's slopkernels looking?

##### **Wozeparrot** [[00:42:13](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2533)]
I have a PR for that. I just need to merge it, and then we can tag a release.

##### **Chenyu** [[00:42:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2546)]
Let's tag next week.

##### **Wozeparrot** [[00:42:31](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2551)]
Okay.

##### **Chenyu** [[00:42:32](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2552)]
Yeah, assuming we've got the new rangeify and, I don't know, faster everything. Does that increase the package size by a lot?

##### **Wozeparrot** [[00:42:51](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2571)]
Does it print package size anywhere?

##### **Chrism** [[00:42:55](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2575)]
The package size is already big because of autogen.

##### **Wozeparrot** [[00:42:59](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2579)]
Yeah.

##### **Chenyu** [[00:43:00](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2580)]
But is it the same magnitude of big?

##### **Chenyu** [[00:43:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2592)]
OK, I don't know. I don't know if people care about package size. We should try to make it reasonable.

##### **Wozeparrot** [[00:43:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2598)]
I think it's up by 300 kilobytes.

##### **Chenyu** [[00:43:21](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2601)]
That's fine.

##### **Wozeparrot** [[00:43:23](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2603)]
Yeah, to 3.3 megabytes.

##### **Chenyu** [[00:43:30](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2610)]
OK. Sounds good. Okay, release. Anything else? Anything? How's comma doing? Is comma happy?

##### **Chrism** [[00:43:51](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2631)]
Yeah, I think so. They're reluctant to ship slop kernels. I keep telling them they can make their model faster. They're willing to use that, but that's the way it is.

##### **Chenyu** [[00:44:04](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2644)]
Oh, we want slop kernels for the comma model?

##### **Chrism** [[00:44:09](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2649)]
We want to expose an API that allows them to use their own slop kernels.

##### **Chenyu** [[00:44:14](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2654)]
Just write UIR, and you can run UIR.

##### **Chrism** [[00:44:18](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2658)]
That's what I would tell them. Anyway, I think they have bigger fish to fry than making their model faster right now.

##### **Chenyu** [[00:44:26](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2666)]
I see. We can always train a bigger model and try to make that faster.

##### **Chrism** [[00:44:33](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2673)]
Yeah, I would think that would be important, but I don't work at comma.

##### **Chenyu** [[00:44:38](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2678)]
Oh, probably some of the DSP stuff.

##### **Chrism** [[00:44:41](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2681)]
Yeah, yeah, the DSP is interesting. I think they're kind of excited about this, but at the end of the day, a lot of the speedups I've suggested get the response, "Well, there's other stuff to be working on." I imagine the DSP is a similar story.

##### **Chrism** [[00:45:01](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2701)]
They're happy about the MSM DRM stuff to make it easier for them to get to mainline. I don't think that's going to happen for a little while, but I'm looking forward to when it does.

##### **Chenyu** [[00:45:17](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2717)]
I see. Okay, sounds good. So for tinygrad, let's polish the items we discussed. Try to make sure that next week we can have a nice release that pretty much wraps up this year's development, more or less.

##### **Chenyu** [[00:45:39](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2739)]
Yeah. And then we will see where we are on a lot of these things. Should I try Neon? Can I try Neon now? Is Neon good for writing tinygrad?

##### **Chrism** [[00:45:59](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2759)]
I think it's good. I like it.

##### **Chenyu** [[00:46:05](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2765)]
Do you use Antigravity? Do I need to install Antigravity?

##### **Wozeparrot** [[00:46:09](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2769)]
Unfortunately, you do.

##### **Chenyu** [[00:46:12](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2772)]
I think I changed the policy, but I don't know. Oh, wait, I can use my TinyCorp Google account.

##### **Wozeparrot** [[00:46:20](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2780)]
They changed the policy, but you still can't use it.

##### **Chenyu** [[00:46:25](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2785)]
I really don't want my Google account to be banned for some silly reason.

##### **Chrism** [[00:46:30](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2790)]
That's what people are worried about. Antigravity is not that bad. It's not worth getting your account banned over.

##### **Chenyu** [[00:46:37](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2797)]
Even an account lock from Cloud is less serious than a Google account ban. But I can use my TinyCorp account.

##### **Wozeparrot** [[00:46:48](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2808)]
They changed this, and they'll only restrict Antigravity access on your account.

##### **Chenyu** [[00:46:54](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2814)]
Believe me, I work at Google. So no, I don't believe Google. Okay, I can use my TinyCorp account. That's nice. Oh, okay. Sounds good. Anything else for the meeting?

##### **Chenyu** [[00:47:20](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2840)]
I have a time-sensitive payment question about an existing tinybox order. Could someone from TinyCorp point me to the right private support channel?

##### **Wozeparrot** [[00:47:34](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2854)]
support@tinygrad.org.

##### **Chrism** [[00:47:40](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2860)]
Yeah.

##### **Chenyu** [[00:47:43](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2863)]
Want to post that?

##### **Chrism** [[00:47:46](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2866)]
Yeah.

##### **Chenyu** [[00:47:52](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2872)]
Okay, I think that's it for this meeting. Thanks, everyone. See you next week. We'll release a good version next week. Thank you. Bye-bye.

##### **Chrism** [[00:48:02](https://www.youtube.com/watch?v=QMxiZWzRrcI&t=2882)]
Bye.
