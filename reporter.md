```javascript
 /**
  * 前端异常监控
  */
 (function(window) {
     'use strict';
     /**
      * 1、减少传数量，在后台拿出UA即可
      * 没必要在前端分析操作系统、浏览器、浏览器版本
      * 
      * 2、减少传数量，在后台拿到refer，这样发生异常的url也不用传输了
      */
     
     /*
        原生ajax函数。用法与jquery ajax一致。
        author:pod4g
        修改时间:2016,02,20
        版本:1.1
        https://github.com/pod4g/qAjax
    */
     // TODO: 作为上报组件的一个功能。简化成只支持JSONP即可
     // 这样就支持IE8+以上的上报了。
     function ajax(opts) {
         var xhr, // 获取ajax对象
             method = opts.type || "GET", // 默认是GET方式
             async = true, // 默认是异步
             cache = true, // 默认缓存ajax结果，只有在JSONP时起作用
             contentType = opts.contentType || 'application/x-www.form-urlencoded', // 默认是表单提交数据格式
             /*
                一、 如果data是object，
                    形如：
                    data: {
                        "aids": 110,
                        "name":"李彦峰",
                        "age":26
                    }    
                    会转成 aids=110&name=李彦峰&age=26
                二、如果data是string
             */
             data = opts.data || {}, // 请求参数
             dataType = opts.dataType,
             type = function(arg) {
                 var t = typeof arg,
                     s;
                 if (t === 'object') {
                     if (arg === null) {
                         return 'null';
                     } else {
                         s = Object.prototype.toString.call(arg);
                         return s.slice(8, -1).toLowerCase();
                     }
                 } else {
                     return t;
                 }
             },
             prop2prame = function(data) {
                 var ret = "",
                     prop;
                 if (!data || type(data) !== 'object') {
                     return ret;
                 }
                 for (prop in data) {
                     var val = data[prop];
                     if (type(val) === "array") {
                         for (var i = 0, l = val.length; i < l; i++) {
                             ret += prop + "=" + val[i] + "&";
                         }
                     } else {
                         ret += prop + "=" + val + "&";
                     }
                 }
                 return ret;
             };
         if (dataType && dataType.toLowerCase() === 'jsonp') {
             var callbackParam = opts.jsonp || "callback";
             var callbackParamValue = opts.jsonpCallback || "__my_ajax__" + (+new Date()) + "_" + Math.floor(Math.random() * 10000);
             var url = opts.url;
             if (type(opts.cache) === "boolean") {
                 cache = opts.cache;
             }

             var t = "";
             if (cache) {
                 t = "&_=" + (+new Date());
             }
             var param = prop2prame(data);
             param = param.concat(callbackParam).concat("=").concat(callbackParamValue).concat(t);
             if (url.indexOf('?') == -1) {
                 param = "?" + param;
             } else {
                 param = "&" + param;
             }
             var doJSONP = function(src, success) {
                 var __script__ = document.createElement("script");
                 __script__.type = "text/javascript";
                 __script__.src = src;
                 window[callbackParamValue] = function(text) {
                     if (type(success) === "function") {
                         success(text);
                     }
                     // 执行完毕之后，抹除JSONP标记
                     window[callbackParamValue] = undefined;
                     document.body.removeChild(__script__);
                 }
                 document.body.appendChild(__script__);
                 var timeout = opts.timeout;
                 if (timeout > 0) {
                     setTimeout(function() {
                         window[callbackParamValue] = undefined;
                         document.body.removeChild(__script__);
                     }, timeout)
                 }
             }
             doJSONP(opts.url + param, opts.success || function() {});
         } else {
             xhr = new XMLHttpRequest();
             if (opts.async != undefined) {
                 async = opts.async;
             }
             var url = opts.url;
             if (opts.cache != undefined) {
                 cache = opts.cache;
             }
             if (!cache) {
                 if (url.indexOf('?') == -1) {
                     url += "?__my_ajax__=" + (+new Date());
                 } else {
                     url += "&__my_ajax__=" + (+new Date());
                 }
             }
             var errorHandler = opts.error;
             try {
                 // console.log(opts);
                 // 建立与服务端的连接
                 xhr.open(method, opts.url, async);
                 // 设置 POST 请求需要的header
                 if (method.toUpperCase() === "POST") {
                     xhr.setRequestHeader('Content-Type', contentType);
                 }

                 if (type(data) === "object") {
                     data = prop2prame(data);
                 }
                 // 发送参数
                 xhr.send(data);
                 /*
                    error回调
                    1、XMLHttpRequest
                    2、textStatus: "timeout", "error", "notmodified" 和 "parsererror"。
                    3、errorThrown
                 */
                 var errorHandler = opts.error;
                 var successHandler = opts.success;
                 xhr.onreadystatechange = function() {
                         if (xhr.readyState === 4 && xhr.status === 200) {
                             if (successHandler && type(successHandler) === "function") {
                                 var arg = xhr.responseText;
                                 /*
                                     contentType：设置request header，content-type的值
                                     dataType：希望服务器端返回过来的值的类型（xml, json, script, html）
                                 */
                                 if (dataType === "json") {
                                     arg = JSON.parse(xhr.responseText);
                                 } else if (dataType === "text" || dataType === "html" || dataType === "script") {
                                     arg = xhr.responseText;
                                 } else if (dataType === "xml") {
                                     arg = xhr.responseXML;
                                 }
                                 successHandler(arg);
                             }
                         }
                         if (xhr.status !== 200) {
                             errorHandler(xhr, "error", "");
                         }
                     }
                     // 设置过期
                 var timeout = opts.timeout;
                 if (async && timeout > 0) {
                     setTimeout(function() {
                         errorHandler(xhr, "timeout", "");
                         xhr.abort();
                     }, timeout);
                 }
             } catch (e) {
                 if (errorHandler && type(errorHandler) === "function") {
                     errorHandler(xhr, "error", e);
                 }
             }

         }
     }

     function addEvent(obj, event, handler) {
         if (obj.addEventListener) {
             obj.addEventListener(event, handler);
         } else if (obj.attachEvent) {
             obj.attachEvent('on' + event, handler);
         } else {
             var oldHandler = obj['on' + event];
             obj['on' + event] = function() {
                 oldHandler.call(obj);
                 handler.call(obj);
             }
         }
     }

     function isFunctionOrObject(obj) {
         var type = typeof obj;
         return type === 'function' || type === 'object';
     }

     // hook console
     (function() {

         function errorHook(msg) {
             var type = typeof msg;
             var err = {
                 "type": "主动上报的error"
             }
             if (type === 'string' || type === 'number') {
                 err.message = msg;
             } else if (type === 'object') {
                 err.message = msg.message || '';
                 err.filename = msg.filename || '';
                 err.lineno = msg.lineno || '';
                 err.colno = msg.colno || '';
             }
             console.log('触发主动上报error' + JSON.stringify(err));
             // request('//120.13.22.23/error_reciver', JSON.stringify(error));
         }

         function warnHook(msg) {
             console.log('触发主动上报warn' + JSON.stringify({
                 "type": "warn",
                 "message": "msg"
             }));
             // request('//120.13.22.23/error_reciver', JSON.stringify({
             //     type: 'warn',
             //     message: msg
             // }));
         }

         var console = window.console;
         if (console) {
             var oError = console.error;
             var oWarn = console.warn;
             if (isFunctionOrObject(oError)) {
                 console.error = function(msg) {
                     try {
                         oError.call(console, msg);
                         errorHook(msg);
                     } catch (e) { // 必须有参数，在IE8下会报 “缺少标识符” 错误
                         errorHook(msg);
                     }
                 }
             }
             if (isFunctionOrObject(oWarn)) {
                 console.warn = function(msg) {
                     try {
                         oWarn.call(console, msg);
                         warnHook();
                     } catch (e) { // 必须有参数，在IE8下会报 “缺少标识符” 错误
                         warnHook();
                     }
                 }
             }
         } else {
             window.console = {
                 error: function(msg) {
                     errorHook(msg);
                 },
                 warn: function(msg) {
                     warnHook(msg);
                 }
             }
         }
     }());


     addEvent(window, 'error', function(e) {
         e = e || event;
         var error = {
             type: 'error',
             message: e.message,
             filename: e.filename,
             lineno: e.lineno,
             colno: e.colno
         }
         console.log('应该上报一次，代码执行异常类型。信息：', JSON.stringify(error));
         // e.preventDefault(); // 不报错
         // request('//120.13.22.23/error_reciver', error);
     });

     addEvent(window, 'load', function() {
         var imgs = document.getElementsByTagName('img'),
             brokens = [],
             img, i = 0;
         while (img = imgs[i++]) {
             if (!img.complete || (img.naturalWidth === 0 && img.naturalHeight === 0)) {
                 brokens.push(img.src);
             }
         }
         console.log('应该上报一次，图片挂了。信息：', JSON.stringify(brokens));
     });

     // console.error('主动上报的error');
     // console.warn('主动上报的warn');

 }(window));
```