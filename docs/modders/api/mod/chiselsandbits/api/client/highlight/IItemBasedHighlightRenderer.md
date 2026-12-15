--- 
title: IItemBasedHighlightRenderer
aside: false 
sidebar: false 
---
_Package:_ [mod.chiselsandbits.api.client.highlight](index)  
# Interface IItemBasedHighlightRenderer  
---
<div class="type-signature"><span class="modifiers">public interface </span><span class="element-name type-name-label">IItemBasedHighlightRenderer</span></div>  

  

Indicates a renderer that is used to render custom highlights for items.  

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
  <tr><td><code>void</code></td><td><code><a href="#extractState(net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker,com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore)" class="member-name-link">extractState</a><wbr>(net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker,<br> com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Extracts the current state of the highlight rendering for the current item.</div><br></td></tr>
  <tr><td><code>boolean</code></td><td><code><a href="#shouldDrawDefaultHighlight(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">shouldDrawDefaultHighlight</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the given player is allowed to use the<br>default render method.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submitHighlightGeometry(net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submitHighlightGeometry</a><wbr>(net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the highlight geometry for the current item to be rendered.</div><br></td></tr>
  </tbody>
</table>
== Instance Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>void</code></td><td><code><a href="#extractState(net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker,com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore)" class="member-name-link">extractState</a><wbr>(net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker,<br> com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Extracts the current state of the highlight rendering for the current item.</div><br></td></tr>
  <tr><td><code>boolean</code></td><td><code><a href="#shouldDrawDefaultHighlight(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">shouldDrawDefaultHighlight</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the given player is allowed to use the<br>default render method.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submitHighlightGeometry(net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submitHighlightGeometry</a><wbr>(net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the highlight geometry for the current item to be rendered.</div><br></td></tr>
  </tbody>
</table>
== Abstract Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>void</code></td><td><code><a href="#extractState(net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker,com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore)" class="member-name-link">extractState</a><wbr>(net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,<br> net.minecraft.client.Camera&nbsp;camera,<br> net.minecraft.client.DeltaTracker&nbsp;deltaTracker,<br> com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Extracts the current state of the highlight rendering for the current item.</div><br></td></tr>
  <tr><td><code>boolean</code></td><td><code><a href="#shouldDrawDefaultHighlight(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">shouldDrawDefaultHighlight</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the given player is allowed to use the<br>default render method.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#submitHighlightGeometry(net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)" class="member-name-link">submitHighlightGeometry</a><wbr>(net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,<br> com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,<br> net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,<br> com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</code></td><td><div class="block">Submits the highlight geometry for the current item to be rendered.</div><br></td></tr>
  </tbody>
</table>
:::
  
  
  

  

  

  

  

  

<!-- JavaMarkContainer Depth: 1 -->
::::: info Method Details  
<section id="shouldDrawDefaultHighlight(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)">

:::tabs
== shouldDrawDefaultHighlight
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">boolean</span>&nbsp;<span class="element-name">shouldDrawDefaultHighlight</span><wbr><span class="parameters">(net.minecraft.world.entity.player.Player&nbsp;playerEntity,
 net.minecraft.world.item.ItemStack&nbsp;stack)</span></div>
Indicates if the given player is allowed to use the
default render method.
<p>
If this is false.The default highlight rendering is cancelled.</p>
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>playerEntity</code> - The player entity in question.</dd>
<dd><code>stack</code> - The item stack in question.</dd>
<dt>Returns:</dt>
<dd>True to let minecraft handle the highlight rendering, false when not.</dd>
</dl>
</div>
:::


</section>

<section id="extractState(net.minecraft.client.renderer.state.level.LevelRenderState,net.minecraft.client.multiplayer.ClientLevel,net.minecraft.client.Camera,net.minecraft.client.DeltaTracker,com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore)">

:::tabs
== extractState
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">extractState</span><wbr><span class="parameters">(net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,
 net.minecraft.client.multiplayer.ClientLevel&nbsp;clientLevel,
 net.minecraft.client.Camera&nbsp;camera,
 net.minecraft.client.DeltaTracker&nbsp;deltaTracker,
 com.communi.suggestu.scena.core.client.event.IExtractLevelRenderStateEvent.IRenderStateStore&nbsp;store)</span></div>
Extracts the current state of the highlight rendering for the current item.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>levelRenderState</code> - The current levels render state.</dd>
<dd><code>clientLevel</code> - The current client level.</dd>
<dd><code>camera</code> - The current camera.</dd>
<dd><code>deltaTracker</code> - The current delta tracker.</dd>
<dd><code>store</code> - The store to store the extracted state in.</dd>
</dl>
</div>
:::


</section>

<section id="submitHighlightGeometry(net.minecraft.client.renderer.SubmitNodeCollector,com.mojang.blaze3d.vertex.PoseStack,net.minecraft.client.renderer.state.level.LevelRenderState,com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore)">

:::tabs
== submitHighlightGeometry
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">submitHighlightGeometry</span><wbr><span class="parameters">(net.minecraft.client.renderer.SubmitNodeCollector&nbsp;submitNodeCollector,
 com.mojang.blaze3d.vertex.PoseStack&nbsp;poseStack,
 net.minecraft.client.renderer.state.level.LevelRenderState&nbsp;levelRenderState,
 com.communi.suggestu.scena.core.client.event.ISubmitCustomGeometryEvent.IRenderStateStore&nbsp;store)</span></div>
Submits the highlight geometry for the current item to be rendered.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>submitNodeCollector</code> - The submit node collector.</dd>
<dd><code>poseStack</code> - The pose stack.</dd>
<dd><code>levelRenderState</code> - The level render state.</dd>
<dd><code>store</code> - The render state store.</dd>
</dl>
</div>
:::


</section>

:::::
  

