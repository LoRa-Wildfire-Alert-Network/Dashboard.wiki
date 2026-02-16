<html>
<body>
<!--StartFragment--><h1 data-start="181" data-end="208">LoRa Wildfire Backend API</h1>
<p data-start="210" data-end="289"><strong data-start="210" data-end="222">Version:</strong> 0.1.0<br data-start="228" data-end="231">
<strong data-start="231" data-end="240">Spec:</strong> OpenAPI 3.1<br data-start="252" data-end="255">
<strong data-start="255" data-end="273">Endpoint Root:</strong> <code data-start="274" data-end="289">/openapi.json</code></p>
<p data-start="291" data-end="386">This API provides telemetry and node information for the LoRa Wildfire Alert Network dashboard.</p>
<hr data-start="388" data-end="391">
<h2 data-start="393" data-end="402">Health</h2>
<h3 data-start="404" data-end="421"><code data-start="408" data-end="421">GET /health</code></h3>
<p data-start="422" data-end="455">Checks if the backend is running.</p>
<p data-start="457" data-end="469"><strong data-start="457" data-end="469">Response</strong></p>
<pre class="overflow-visible! px-0!" data-start="470" data-end="497"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-number">200</span></span><span> OK
</span><span><span class="hljs-string">"string"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="499" data-end="502">
<h2 data-start="504" data-end="512">Nodes</h2>
<h3 data-start="514" data-end="530"><code data-start="518" data-end="530">GET /nodes</code></h3>
<p data-start="531" data-end="573">Returns a list of registered sensor nodes.</p>
<p data-start="575" data-end="587"><strong data-start="575" data-end="587">Response</strong></p>
<pre class="overflow-visible! px-0!" data-start="588" data-end="693"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">[</span></span><span>
  </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"node_id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"device_eui"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"last_seen"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"timestamp"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="695" data-end="698">
<h3 data-start="700" data-end="733"><code data-start="704" data-end="733">GET /nodes/{node_id}/latest</code></h3>
<p data-start="734" data-end="790">Returns the latest telemetry record for a specific node.</p>
<p data-start="792" data-end="811"><strong data-start="792" data-end="811">Path Parameters</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | Type | Description
-- | -- | --
node_id | string | Node identifier

</div></div>
<hr data-start="2143" data-end="2146">
<h2 data-start="2148" data-end="2163">Error Format</h2>
<p data-start="2165" data-end="2190">Validation errors return:</p>
<pre class="overflow-visible! px-0!" data-start="2192" data-end="2311"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"loc"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"msg"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2313" data-end="2316">
<h2 data-start="2318" data-end="2326">Notes</h2>
<ul data-start="2327" data-end="2490">
<li data-start="2327" data-end="2351">
<p data-start="2329" data-end="2351">All responses are JSON</p>
</li>
<li data-start="2352" data-end="2387">
<p data-start="2354" data-end="2387">Timestamps use ISO8601 UTC format</p>
</li>
<li data-start="2388" data-end="2425">
<p data-start="2390" data-end="2425">Default telemetry limit is 500 rows</p>
</li>
<li data-start="2426" data-end="2490">
<p data-start="2428" data-end="2490">Map endpoints return optimized payloads for frontend rendering</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><h1 data-start="181" data-end="208">LoRa Wildfire Backend API</h1>
<p data-start="210" data-end="289"><strong data-start="210" data-end="222">Version:</strong> 0.1.0<br data-start="228" data-end="231">
<strong data-start="231" data-end="240">Spec:</strong> OpenAPI 3.1<br data-start="252" data-end="255">
<strong data-start="255" data-end="273">Endpoint Root:</strong> <code data-start="274" data-end="289">/openapi.json</code></p>
<p data-start="291" data-end="386">This API provides telemetry and node information for the LoRa Wildfire Alert Network dashboard.</p>
<hr data-start="388" data-end="391">
<h2 data-start="393" data-end="402">Health</h2>
<h3 data-start="404" data-end="421"><code data-start="408" data-end="421">GET /health</code></h3>
<p data-start="422" data-end="455">Checks if the backend is running.</p>
<p data-start="457" data-end="469"><strong data-start="457" data-end="469">Response</strong></p>
<pre class="overflow-visible! px-0!" data-start="470" data-end="497"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-number">200</span></span><span> OK
</span><span><span class="hljs-string">"string"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="499" data-end="502">
<h2 data-start="504" data-end="512">Nodes</h2>
<h3 data-start="514" data-end="530"><code data-start="518" data-end="530">GET /nodes</code></h3>
<p data-start="531" data-end="573">Returns a list of registered sensor nodes.</p>
<p data-start="575" data-end="587"><strong data-start="575" data-end="587">Response</strong></p>
<pre class="overflow-visible! px-0!" data-start="588" data-end="693"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">[</span></span><span>
  </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"node_id"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"device_eui"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"last_seen"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"timestamp"</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span>
</span><span><span class="hljs-punctuation">]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="695" data-end="698">
<h3 data-start="700" data-end="733"><code data-start="704" data-end="733">GET /nodes/{node_id}/latest</code></h3>
<p data-start="734" data-end="790">Returns the latest telemetry record for a specific node.</p>
<p data-start="792" data-end="811"><strong data-start="792" data-end="811">Path Parameters</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Name | Type | Description
-- | -- | --
node_id | string | Node identifier

</div></div>
<hr data-start="2143" data-end="2146">
<h2 data-start="2148" data-end="2163">Error Format</h2>
<p data-start="2165" data-end="2190">Validation errors return:</p>
<pre class="overflow-visible! px-0!" data-start="2192" data-end="2311"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>
    </span><span><span class="hljs-punctuation">{</span></span><span>
      </span><span><span class="hljs-attr">"loc"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span> </span><span><span class="hljs-number">0</span></span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"msg"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span><span class="hljs-punctuation">,</span></span><span>
      </span><span><span class="hljs-attr">"type"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"string"</span></span><span>
    </span><span><span class="hljs-punctuation">}</span></span><span>
  </span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2313" data-end="2316">
<h2 data-start="2318" data-end="2326">Notes</h2>
<ul data-start="2327" data-end="2490">
<li data-start="2327" data-end="2351">
<p data-start="2329" data-end="2351">All responses are JSON</p>
</li>
<li data-start="2352" data-end="2387">
<p data-start="2354" data-end="2387">Timestamps use ISO8601 UTC format</p>
</li>
<li data-start="2388" data-end="2425">
<p data-start="2390" data-end="2425">Default telemetry limit is 500 rows</p>
</li>
<li data-start="2426" data-end="2490">
<p data-start="2428" data-end="2490">Map endpoints return optimized payloads for frontend rendering</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>