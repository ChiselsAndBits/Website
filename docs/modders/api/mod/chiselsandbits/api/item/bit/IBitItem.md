--- 
title: IBitItem
aside: false 
sidebar: false 
---
_Package:_ [mod.chiselsandbits.api.item.bit](index)  
# Interface IBitItem  
**All Extended Interfaces:**  
[IChangeTrackingItem](../change/IChangeTrackingItem), [IChiselingItem](../chisel/IChiselingItem), [ILeftClickControllingItem](../click/ILeftClickControllingItem), [IRightClickControllingItem](../click/IRightClickControllingItem), [IWithModeItem\<IChiselMode\>](../withmode/IWithModeItem)  

---
<div class="type-signature"><span class="modifiers">public interface </span><span class="element-name type-name-label">IBitItem</span><span class="extends-implements"><br/>  
extends <a href="../click/IRightClickControllingItem.html" title="interface in mod.chiselsandbits.api.item.click">IRightClickControllingItem</a>, <a href="../withmode/IWithModeItem.html" title="interface in mod.chiselsandbits.api.item.withmode">IWithModeItem</a>&lt;<a href="../../chiseling/mode/IChiselMode.html" title="interface in mod.chiselsandbits.api.chiseling.mode">IChiselMode</a>&gt;, <a href="../change/IChangeTrackingItem.html" title="interface in mod.chiselsandbits.api.item.change">IChangeTrackingItem</a>, <a href="../chisel/IChiselingItem.html" title="interface in mod.chiselsandbits.api.item.chisel">IChiselingItem</a></span></div>  

  

Represents an item which is a single bit.  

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
  <tr><td><code>boolean</code></td><td><code><a href="#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">canUse</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the player can use the item in the current interaction.</div><br></td></tr>
  <tr><td><code><a href="../../blockinformation/BlockInformation.html" title="class in mod.chiselsandbits.api.blockinformation">BlockInformation</a></code></td><td><code><a href="#getBlockInformation(net.minecraft.world.item.ItemStack)" class="member-name-link">getBlockInformation</a><wbr>(net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Returns the block information which is contained in a stack with the<br>given bit item.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagBeginning()" class="member-name-link">onMergeOperationWithBagBeginning</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is beginning during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagEnding()" class="member-name-link">onMergeOperationWithBagEnding</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is ending during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  </tbody>
</table>
== Instance Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>boolean</code></td><td><code><a href="#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">canUse</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the player can use the item in the current interaction.</div><br></td></tr>
  <tr><td><code><a href="../../blockinformation/BlockInformation.html" title="class in mod.chiselsandbits.api.blockinformation">BlockInformation</a></code></td><td><code><a href="#getBlockInformation(net.minecraft.world.item.ItemStack)" class="member-name-link">getBlockInformation</a><wbr>(net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Returns the block information which is contained in a stack with the<br>given bit item.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagBeginning()" class="member-name-link">onMergeOperationWithBagBeginning</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is beginning during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagEnding()" class="member-name-link">onMergeOperationWithBagEnding</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is ending during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  </tbody>
</table>
== Abstract Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>boolean</code></td><td><code><a href="#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" class="member-name-link">canUse</a><wbr>(net.minecraft.world.entity.player.Player&nbsp;playerEntity,<br> net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Indicates if the player can use the item in the current interaction.</div><br></td></tr>
  <tr><td><code><a href="../../blockinformation/BlockInformation.html" title="class in mod.chiselsandbits.api.blockinformation">BlockInformation</a></code></td><td><code><a href="#getBlockInformation(net.minecraft.world.item.ItemStack)" class="member-name-link">getBlockInformation</a><wbr>(net.minecraft.world.item.ItemStack&nbsp;stack)</code></td><td><div class="block">Returns the block information which is contained in a stack with the<br>given bit item.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagBeginning()" class="member-name-link">onMergeOperationWithBagBeginning</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is beginning during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#onMergeOperationWithBagEnding()" class="member-name-link">onMergeOperationWithBagEnding</a>()</code></td><td><div class="block">Invoked when a merge operation of a bit inside a bitbag is ending during a shift-click interaction<br>in the bit bag UI.</div><br></td></tr>
  </tbody>
</table>
:::
<!-- JavaMarkContainer Depth: 1 -->
::::: tip Methods inherited from interface&nbsp;mod.chiselsandbits.api.item.chisel.<a href="../chisel/IChiselingItem.html" title="interface in mod.chiselsandbits.api.item.chisel">IChiselingItem</a>
<a href="../chisel/IChiselingItem.html#isDamageableDuringChiseling()" title="isDamageableDuringChiseling()">isDamageableDuringChiseling</a>
:::::
<!-- JavaMarkContainer Depth: 1 -->
::::: tip Methods inherited from interface&nbsp;mod.chiselsandbits.api.item.click.<a href="../click/ILeftClickControllingItem.html" title="interface in mod.chiselsandbits.api.item.click">ILeftClickControllingItem</a>
<a href="../click/ILeftClickControllingItem.html#handleLeftClickProcessing(net.minecraft.world.entity.player.Player,net.minecraft.world.InteractionHand,net.minecraft.core.BlockPos,net.minecraft.core.Direction,mod.chiselsandbits.api.item.click.ClickProcessingState)" title="handleLeftClickProcessing(Player, InteractionHand, BlockPos, Direction, ClickProcessingState)">handleLeftClickProcessing</a>, <a href="../click/ILeftClickControllingItem.html#onLeftClickProcessingEnd(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" title="onLeftClickProcessingEnd(Player, ItemStack)">onLeftClickProcessingEnd</a>
:::::
<!-- JavaMarkContainer Depth: 1 -->
::::: tip Methods inherited from interface&nbsp;mod.chiselsandbits.api.item.click.<a href="../click/IRightClickControllingItem.html" title="interface in mod.chiselsandbits.api.item.click">IRightClickControllingItem</a>
<a href="../click/IRightClickControllingItem.html#handleRightClickProcessing(net.minecraft.world.entity.player.Player,net.minecraft.world.InteractionHand,net.minecraft.core.BlockPos,net.minecraft.core.Direction,mod.chiselsandbits.api.item.click.ClickProcessingState)" title="handleRightClickProcessing(Player, InteractionHand, BlockPos, Direction, ClickProcessingState)">handleRightClickProcessing</a>, <a href="../click/IRightClickControllingItem.html#onRightClickProcessingEnd(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)" title="onRightClickProcessingEnd(Player, ItemStack)">onRightClickProcessingEnd</a>
:::::
<!-- JavaMarkContainer Depth: 1 -->
::::: tip Methods inherited from interface&nbsp;mod.chiselsandbits.api.item.withmode.<a href="../withmode/IWithModeItem.html" title="interface in mod.chiselsandbits.api.item.withmode">IWithModeItem</a>
<a href="../withmode/IWithModeItem.html#getMode(net.minecraft.world.item.ItemStack)" title="getMode(ItemStack)">getMode</a>, <a href="../withmode/IWithModeItem.html#getPossibleModes()" title="getPossibleModes()">getPossibleModes</a>, <a href="../withmode/IWithModeItem.html#requiresUpdateOnClosure()" title="requiresUpdateOnClosure()">requiresUpdateOnClosure</a>, <a href="../withmode/IWithModeItem.html#setMode(net.minecraft.world.item.ItemStack,int)" title="setMode(ItemStack, int)">setMode</a>, <a href="../withmode/IWithModeItem.html#setMode(net.minecraft.world.item.ItemStack,M)" title="setMode(ItemStack, IChiselMode)">setMode</a>
:::::
  
  
  

  

  

  

  

  

<!-- JavaMarkContainer Depth: 1 -->
::::: info Method Details  
<section id="getBlockInformation(net.minecraft.world.item.ItemStack)">

:::tabs
== getBlockInformation
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type"><a href="../../blockinformation/BlockInformation.html" title="class in mod.chiselsandbits.api.blockinformation">BlockInformation</a></span>&nbsp;<span class="element-name">getBlockInformation</span><wbr><span class="parameters">(net.minecraft.world.item.ItemStack&nbsp;stack)</span></div>
Returns the block information which is contained in a stack with the
given bit item.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>stack</code> - The stack which contains this bit item.</dd>
<dt>Returns:</dt>
<dd>The block information contained in this bit item.</dd>
</dl>
</div>
:::


</section>

<section id="onMergeOperationWithBagBeginning()">

:::tabs
== onMergeOperationWithBagBeginning
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">onMergeOperationWithBagBeginning</span>()</div>
Invoked when a merge operation of a bit inside a bitbag is beginning during a shift-click interaction
in the bit bag UI.
</div>
:::


</section>

<section id="onMergeOperationWithBagEnding()">

:::tabs
== onMergeOperationWithBagEnding
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">onMergeOperationWithBagEnding</span>()</div>
Invoked when a merge operation of a bit inside a bitbag is ending during a shift-click interaction
in the bit bag UI.
</div>
:::


</section>

<section id="canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)">

:::tabs
== canUse
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">boolean</span>&nbsp;<span class="element-name">canUse</span><wbr><span class="parameters">(net.minecraft.world.entity.player.Player&nbsp;playerEntity,
 net.minecraft.world.item.ItemStack&nbsp;stack)</span></div>
<div class="block"><span class="description-from-type-label">Description copied from interface:&nbsp;<code><a href="../click/IRightClickControllingItem.html#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)">IRightClickControllingItem</a></code></span></div>
Indicates if the player can use the item in the current interaction.
If this returns false, then no processing is performed and the interaction
event is cancelled.
<dl class="notes">
<dt>Specified by:</dt>
<dd><code><a href="../click/ILeftClickControllingItem.html#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)">canUse</a></code>&nbsp;in interface&nbsp;<code><a href="../click/ILeftClickControllingItem.html" title="interface in mod.chiselsandbits.api.item.click">ILeftClickControllingItem</a></code></dd>
<dt>Specified by:</dt>
<dd><code><a href="../click/IRightClickControllingItem.html#canUse(net.minecraft.world.entity.player.Player,net.minecraft.world.item.ItemStack)">canUse</a></code>&nbsp;in interface&nbsp;<code><a href="../click/IRightClickControllingItem.html" title="interface in mod.chiselsandbits.api.item.click">IRightClickControllingItem</a></code></dd>
<dt>Parameters:</dt>
<dd><code>playerEntity</code> - The player in question.</dd>
<dd><code>stack</code> - item stack associated with the operation.</dd>
<dt>Returns:</dt>
<dd>True when useable, false when not.</dd>
</dl>
</div>
:::


</section>

:::::
  

