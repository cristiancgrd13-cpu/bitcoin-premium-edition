/* K-Fees (021.html): service worker mínimo, separado del de Mi cartera.
   - La página va siempre primero a la red y usa la copia guardada solo sin conexión.
   - Nunca guarda llamadas a APIs ni a otros dominios: los saldos son siempre en vivo. */
var V="kf-v1",SHELL=["./021.html","./kfees.webmanifest","./kfees-192.png"];
self.addEventListener("install",function(e){e.waitUntil(caches.open(V).then(function(c){return c.addAll(SHELL)}).catch(function(){}));self.skipWaiting()});
self.addEventListener("activate",function(e){e.waitUntil(caches.keys().then(function(K){return Promise.all(K.filter(function(k){return k.indexOf("kf-")===0&&k!==V}).map(function(k){return caches.delete(k)}))}).then(function(){return self.clients.claim()}))});
self.addEventListener("fetch",function(e){var r=e.request,u=new URL(r.url);
 if(r.method!=="GET"||u.origin!==location.origin)return;
 if(r.mode==="navigate"||/\.(html|webmanifest)$/.test(u.pathname)){e.respondWith(fetch(r).then(function(res){if(res.ok){var cp=res.clone();caches.open(V).then(function(c){c.put(r,cp)})}return res}).catch(function(){return caches.match(r,{ignoreSearch:true}).then(function(m){return m||caches.match("./021.html")})}));return}
 if(/\/kfees-[^/]*\.png$/.test(u.pathname)){e.respondWith(caches.open(V).then(function(c){return c.match(r).then(function(m){var n=fetch(r).then(function(res){if(res.ok)c.put(r,res.clone());return res}).catch(function(){return m});return m||n})}))}
});
