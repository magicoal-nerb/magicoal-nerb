computational geometrer, computer graphics, simulations, programming languages, networking, game dev, physics, systems. :)   
*also an absolute minimalist*   

i usually post snippets of what i program on here, and [gists of stuff](https://gist.github.com/magicoal-nerb) i'm prototyping... check it out!   

currently working on: impulse2 (a pure C, vectorized TGS-soft solver based off of [impulse](https://github.com/magicoal-nerb/impulse)), and luna (two pass optimizing compiled language using a luau-like syntax)

*[ggpu (custom vulkan 1.4 wrapper based off of no graphics api)](https://github.com/magicoal-nerb/ggpu/tree/main)*   
*also, thank you [@Nobonet](https://github.com/nobonet) for the yi model !!*   
<img width="650" height="400" alt="image" src="https://github.com/user-attachments/assets/3b283f7e-2386-4e04-b6d5-35be2e678d0b" />

*ggpu + impulse2 + luna :3*

https://github.com/user-attachments/assets/d5fc0cb6-78dc-43da-a7cf-9e1f1b1180a0


[goblox!!](https://www.youtube.com/watch?v=EDB4-SV2CC4)
[impulse demo!!](https://github.com/magicoal-nerb/impulse)
[luvm!!](https://github.com/magicoal-nerb/luvm)

*luna*

```luau
-- cascaded shadow map :o
function nphCsmRecord(csm: Ptr<NophCsm>, cmd: GpuCommandBuffer, instancePass: Ptr<Const<NophInstancePass>>, extra: NophCsmExtraDraw, user: Ptr<void>)
    local push = csm.push

    gpuBarrier(cmd, kAllStage, kComputeStage)
    gpuDispatch(&csm.resetPipeline, cmd, &push, 1, 1, 1)
    gpuBarrier(cmd, kComputeStage, kComputeStage)

    if csm.frame.clusterCount ~= 0 then
        gpuDispatch(&csm.cullPipeline, cmd, &push, csm.frame.clusterCount, 1, 1)
    end

    gpuBarrierHazards(cmd, kComputeStage, kAllStage, kIndirectHazard)

    local stride = (sizeof($u32) :: u32) * 4
    for i = 0, NPH_CSM_CASCADES - 1 do
        local pass = instancePass[0]
        memcpy(pass.mvp :: Ptr<void>, csm.frame.cascades[i].mvp :: Ptr<Const<void>>, sizeof($f32) * 16)

        gpuBeginRenderPass(cmd, {
            depthTarget = { image = csm.images[i], loadOp = kClear, storeOp = kStore, clearDepth = 0 },
        })

        local index = i :: u32
        gpuDrawIndirectCount(&csm.shadowPipeline, cmd, &pass,
            csm.drawCommands, index * csm.maxInstances * stride,
            csm.counters, index * (sizeof($u32) :: u32),
            csm.maxInstances, stride)

        if extra ~= nil then
            extra(cmd, pass.mvp, user)
        end

        gpuEndRenderPass(cmd)
    end
end
```

<img width="128" height="128" alt="luna" src="https://github.com/user-attachments/assets/0a46cf5c-1e73-47a3-975f-a3e7df2e82c3" />

...
