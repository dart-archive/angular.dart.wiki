# Profiling AngularDart Applications with Web Tracing Framework / Dart Observatory

AngularDart is a framework for building Web-Applications. The job of the framework is to handle common repetitive tasks and abstract away the drudgery of building against the low level API. As such it is a black box to most applications. When performance problems arise, there needs to be a way to understand what the framework is doing.

## Web Tracing Framework

[Web Tracing Framework](http://google.github.io/tracing-framework/) is an independent project for Rich instrumenting, analyzing, and visualizing any applications web apps. You can install the WTF plugin for [Chrome](https://chrome.google.com/webstore/detail/web-tracing-framework/gmdhhnlkjmknaopofnadmoamhmnlicme) and [FireFox](https://tracing-framework.appspot.com/CURRENT/web-tracing-framework.xpi). Enabling WTF will negatively impact the performance of the AngularDart application and will skew the results. Keep this in mind when using it.

## Dart Observatory

[Dart Observatory](https://www.dartlang.org/tools/observatory/) is a Dart VM specific instrumentation. Unlike WTF (tracing based analysis) the Observatory is statistical sampling based. This means that enabling Observatory has negligible impact on the application being profiled.


## Instrumentation

AngularDart lifecycle has been pre-instrumented using scopes and ranges. Both scopes and ranges show as a duration with a given start and end. Scopes are strictly nested (think stack traces, method calling each other), whereas ranges are not strictly nested (think asynchronous operations such as http.) 

AngularDart auto detects the presence of WTF and enables the instrumentation. This works in Dartium, Dart2js, developer and minified mode. If WTF is not present then the Scopes are maped to Dart [UserTag](https://api.dartlang.org/apidocs/channels/stable/dartdoc-viewer/dart-profiler.UserTag)s which allows them to be visualized in [Dart Observatory](https://www.dartlang.org/tools/observatory/).

## Overview

![WTF Screenshot](wtf-screenshot.png)
Above is an example of the kind of insight which can be gained using WTF. To better understand the scopes see [ng_tracing.dart](https://github.com/angular/angular.dart/blob/master/lib/ng_tracing.dart).

## Instrumenting your Application

You can also use instrument your application code with the same [API](https://github.com/angular/angular.dart/blob/master/lib/tracing.dart).
