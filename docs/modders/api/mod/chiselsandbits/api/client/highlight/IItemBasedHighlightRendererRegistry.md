--- 
title: IItemBasedHighlightRendererRegistry
aside: false 
sidebar: false 
---
_Package:_ [mod.chiselsandbits.api.client.highlight](index)  
# Interface IItemBasedHighlightRendererRegistry  
---
<div class="type-signature"><span class="modifiers">public interface </span><span class="element-name type-name-label">IItemBasedHighlightRendererRegistry</span></div>  

  

Registry for item based highlight renderers.
This registry is used to register item based highlight renderers for items.  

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
  <tr><td><code>static <a href="IItemBasedHighlightRendererRegistry.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRendererRegistry</a></code></td><td><code><a href="#getInstance()" class="member-name-link">getInstance</a>()</code></td><td><div class="block">Returns the instance of the registry.</div><br></td></tr>
  <tr><td><code>void</code></td><td><code><a href="#register(net.minecraft.world.item.Item,mod.chiselsandbits.api.client.highlight.IItemBasedHighlightRenderer)" class="member-name-link">register</a><wbr>(net.minecraft.world.item.Item&nbsp;item,<br> <a href="IItemBasedHighlightRenderer.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRenderer</a>&nbsp;renderer)</code></td><td><div class="block">Registers an item based highlight renderer for the given item.</div><br></td></tr>
  </tbody>
</table>
== Static Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>static <a href="IItemBasedHighlightRendererRegistry.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRendererRegistry</a></code></td><td><code><a href="#getInstance()" class="member-name-link">getInstance</a>()</code></td><td><div class="block">Returns the instance of the registry.</div><br></td></tr>
  </tbody>
</table>
== Instance Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>void</code></td><td><code><a href="#register(net.minecraft.world.item.Item,mod.chiselsandbits.api.client.highlight.IItemBasedHighlightRenderer)" class="member-name-link">register</a><wbr>(net.minecraft.world.item.Item&nbsp;item,<br> <a href="IItemBasedHighlightRenderer.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRenderer</a>&nbsp;renderer)</code></td><td><div class="block">Registers an item based highlight renderer for the given item.</div><br></td></tr>
  </tbody>
</table>
== Abstract Methods
<table class="stretched-table">
  <thead>
    <tr><th>Modifier and Type</th><th>Method</th><th>Description</th></tr>
  </thead>
  <tbody>
  <tr><td><code>void</code></td><td><code><a href="#register(net.minecraft.world.item.Item,mod.chiselsandbits.api.client.highlight.IItemBasedHighlightRenderer)" class="member-name-link">register</a><wbr>(net.minecraft.world.item.Item&nbsp;item,<br> <a href="IItemBasedHighlightRenderer.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRenderer</a>&nbsp;renderer)</code></td><td><div class="block">Registers an item based highlight renderer for the given item.</div><br></td></tr>
  </tbody>
</table>
:::
  
  
  

  

  

  

  

  

<!-- JavaMarkContainer Depth: 1 -->
::::: info Method Details  
<section id="getInstance()">

:::tabs
== getInstance
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">static</span>&nbsp;<span class="return-type"><a href="IItemBasedHighlightRendererRegistry.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRendererRegistry</a></span>&nbsp;<span class="element-name">getInstance</span>()</div>
Returns the instance of the registry.
<dl class="notes">
<dt>Returns:</dt>
<dd>The instance of the registry.</dd>
</dl>
</div>
:::


</section>

<section id="register(net.minecraft.world.item.Item,mod.chiselsandbits.api.client.highlight.IItemBasedHighlightRenderer)">

:::tabs
== register
<div class="horizontal-scroll">
<div class="member-signature"><span class="return-type">void</span>&nbsp;<span class="element-name">register</span><wbr><span class="parameters">(net.minecraft.world.item.Item&nbsp;item,
 <a href="IItemBasedHighlightRenderer.html" title="interface in mod.chiselsandbits.api.client.highlight">IItemBasedHighlightRenderer</a>&nbsp;renderer)</span></div>
Registers an item based highlight renderer for the given item.
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>item</code> - The item to register the renderer for.</dd>
<dd><code>renderer</code> - The renderer to register.</dd>
</dl>
</div>
:::


</section>

:::::
  

