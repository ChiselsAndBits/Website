--- 
title: IChiselContextPreviewRenderer
aside: false 
sidebar: false 
---
_Package:_ [mod.chiselsandbits.api.client.render.preview.chiseling](index)  
# Interface IChiselContextPreviewRenderer\<T\>  
**Type Parameters:**  
T - The type of the render state which is extracted and submitted.  

---
<div class="type-signature"><span class="modifiers">public interface </span><span class="element-name type-name-label">IChiselContextPreviewRenderer&lt;T&gt;</span></div>  

  

Renderer which is used to render the chiseling preview.  

<dl class="notes"></dl>  

<!-- ========== METHOD SUMMARY =========== -->
Method Summary  
:::tabs key:method-summary-table
== All Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code><a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a></code></td><td><code><a href="#extractState(mod.chiselsandbits.api.chiseling.IChiselingContext,net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker)" class="member-name-link">extractState</a><wbr>(<a href="../../../../chiseling/IChiselingContext.html" title="interface in mod.chiselsandbits.api.chiseling">IChiselingContext</a>&nbsp;context,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker)</code></td><td><div class="block">Extracts the state of the renderer to be stored in the render state.</div><br></td></tr>
  <tr><td><code>net.minecraft.resources.Identifier</code></td><td><code><a href="#getId()" class="member-name-link">getId</a>()</code></td><td><div class="block">The id of the renderer.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submit(T,net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submit</a><wbr>(<a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a>&nbsp;renderState,<br> net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the render state to be rendered.</div><br></td></tr>
  </tbody>
</table>
== Instance Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code><a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a></code></td><td><code><a href="#extractState(mod.chiselsandbits.api.chiseling.IChiselingContext,net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker)" class="member-name-link">extractState</a><wbr>(<a href="../../../../chiseling/IChiselingContext.html" title="interface in mod.chiselsandbits.api.chiseling">IChiselingContext</a>&nbsp;context,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker)</code></td><td><div class="block">Extracts the state of the renderer to be stored in the render state.</div><br></td></tr>
  <tr><td><code>net.minecraft.resources.Identifier</code></td><td><code><a href="#getId()" class="member-name-link">getId</a>()</code></td><td><div class="block">The id of the renderer.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submit(T,net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submit</a><wbr>(<a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a>&nbsp;renderState,<br> net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the render state to be rendered.</div><br></td></tr>
  </tbody>
</table>
== Abstract Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code><a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a></code></td><td><code><a href="#extractState(mod.chiselsandbits.api.chiseling.IChiselingContext,net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker)" class="member-name-link">extractState</a><wbr>(<a href="../../../../chiseling/IChiselingContext.html" title="interface in mod.chiselsandbits.api.chiseling">IChiselingContext</a>&nbsp;context,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker)</code></td><td><div class="block">Extracts the state of the renderer to be stored in the render state.</div><br></td></tr>
  <tr><td><code>net.minecraft.resources.Identifier</code></td><td><code><a href="#getId()" class="member-name-link">getId</a>()</code></td><td><div class="block">The id of the renderer.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submit(T,net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submit</a><wbr>(<a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a>&nbsp;renderState,<br> net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the render state to be rendered.</div><br></td></tr>
  </tbody>
</table>
:::
  
  
  

  

  

  

  

  

<!-- JavaMarkContainer Depth: 1 -->
::::: info Method Details  
<section id="getId()">

:::tabs
== getId
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">net.minecraft.resources.Identifier</span>&nbsp;<span class="element-name">getId</span>()</div>
The id of the renderer.
Used to give the player a selection option for the preview renderer.
<dl class="notes">
<dt>Returns:</dt>
<dd>The id of the preview renderer.</dd>
</dl>
</div>
:::


</section>

<section id="extractState(mod.chiselsandbits.api.chiseling.IChiselingContext,net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker)">

:::tabs
== extractState
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type"><a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a></span>&nbsp;<span class="element-name">extractState</span><wbr><span class="parameters">(<a href="../../../../chiseling/IChiselingContext.html" title="interface in mod.chiselsandbits.api.chiseling">IChiselingContext</a>&nbsp;context,
 net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,
 net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,
 net.minecraft.client.Camera&nbsp;camera,
 net.minecraft.client.DeltaTracker&nbsp;deltaTracker)</span></div>
Extracts the state of the renderer to be stored in the render state.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>context</code> - The chiseling context to extract the state from.</dd>
<dd><code>levelRenderState</code> - The current level render state.</dd>
<dd><code>clientLevel</code> - The client level in which the preview is being rendered.</dd>
<dd><code>camera</code> - The camera which is used to render the preview.</dd>
<dd><code>deltaTracker</code> - The delta tracker which is used to render the preview.</dd>
<dt>Returns:</dt>
<dd>The state of the renderer to be stored in the render state.</dd>
</dl>
</div>
:::


</section>

<section id="submit(T,net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)">

:::tabs
== submit
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">submit</span><wbr><span class="parameters">(<a href="#type-param-T" title="type parameter in IChiselContextPreviewRenderer">T</a>&nbsp;renderState,
 net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,
 com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,
 net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,
 com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</span></div>
Submits the render state to be rendered.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>renderState</code> - The render state to be rendered.</dd>
<dd><code>submitNodeCollector</code> - The submit node collector.</dd>
<dd><code>poseStack</code> - The pose stack.</dd>
<dd><code>levelRenderState</code> - The level render state.</dd>
<dd><code>store</code> - The render state store.</dd>
</dl>
</div>
:::


</section>

:::::
  

