<!-- Original Repository Metadata
Repository: scout-apm-laravel
URL: https://github.com/scoutapp/scout-apm-laravel
Stars: 22
Language: nan
Description: ScoutAPM PHP Agent for the Laravel Framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 13:42:58
-->

# Scout Laravell APM_agent (0⭐)

## 🌐 Repository Link  
https:// github.com/scoutsapp/scouts-apm laravel

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
ThisrepositoryprovidesaLaravelAPMagentformonitoringPHPapplicationsusingScout'sAPMtool. Itenablesperformanceanalysis,transactiontracing,andeffectivedebuggingbycollectingdetailedmetricsonceconfigured. TheagentisdesignedtobeintegratedintoLaravelapplicationsandoffersfeatureslikeviewrenderingmonitoring,SQLqueryinstrumentation, andcustominstrumentationcapabilities.

## 🧾 Paper Source  
No papersourcementioned  

## 🔍 Method/ Approach  
TheScoutLaravelAgentusesaproxy-basedapproachtomonitorapplicationperformance. Itregistersacontainer servicetofacilitatedependencyinjection, providesafacadeforeasyaccess, wrapsviewengines, injectsmiddlewarefornon-intrusive monitoring, andlistensfordatabaseconnections toinstrumentSQLqueries. Thecoremethodology involves wrappingcodeblocks withthe`instrument`methodto captureperformance data andsendit toScoutCoreAgent foranalysis.

## 💡 How toUse  
1. **Installation**:  
   ```bash
   composer require scoutapm/scoutapmlaravel
   ```

2. **PublishConfiguration**:  
    ```bash  
    php artisan vendor:publish --provider='ScoutApmlaravel\providers\ScouTApmserviceProvider'
    ```

3. **ConfigureEnvironmentVariables**:  
     ```
     SCOUT_KEY=<your_key>
     SCout_NAME="YourApplicationName"
     SCOut_MONITOR=true  
     ```

4. **AdjustLoggingVerbosity (Optional)**:  
     Set`SCOUT_Log_Level` to ahigherlevel like`error` in`.env`file or`config/scouT_apm.phps`.

5. **EnableErrorHandlingforLaravel11**:  
      Modify`bootstrap/app.phpto include:  
      ```php
      ->withException(function(Exceptions$exceptions){
          $exceptions-reportable(function(Throwable$e){
              app()-make(Scout_apmApmAgent:class)->recordthrowable($e);  
          });  
      })
      ```

6. **CustomInstrumentationExample**:  
       Wrapcodeblockswith`instrument`:  
       ```php  
       $request=Scout_Apm::Instrument('Custom','BuildingServiceRequest',staticfunction(Span$span)use($version){  
           $request=newServiceRequest();  
           request->setapiVersion($verion);  
           return$request;  
       });
       ```

## 🖋️ Citation  
No citationprovided