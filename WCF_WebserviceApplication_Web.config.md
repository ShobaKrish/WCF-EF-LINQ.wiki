<?xml version="1.0"?>
<configuration>

  <appSettings>
    <add key="aspnet:UseTaskFriendlySynchronizationContext" value="true" />
  </appSettings>
  <system.web>
    <compilation debug="true" targetFramework="4.7.1" />
    <httpRuntime targetFramework="4.7.1"/>
  </system.web>
  <system.serviceModel>
    <behaviors>
      <serviceBehaviors>
        <behavior name="testBehaviour">
          <!-- To avoid disclosing metadata information, set the values below to false before deployment -->
          <serviceMetadata httpGetEnabled="true" httpsGetEnabled="true"/>
          <!-- To receive exception details in faults for debugging purposes, set the value below to true.  Set to false before deployment to avoid disclosing exception information -->
          <serviceDebug includeExceptionDetailInFaults="false"/>
        </behavior>
      </serviceBehaviors>
    </behaviors>
    <services>
      <service name="WcfServiceApplication2.Service1" behaviorConfiguration="testBehaviour">
        <endpoint address="" binding="basicHttpBinding" contract="WcfServiceApplication2.IService1" bindingConfiguration="Binding1"></endpoint>
        
      </service>
    </services>
    <bindings>
      

      <basicHttpBinding>

        <binding
            name="Binding1"
            hostNameComparisonMode="StrongWildcard"
            receiveTimeout="00:10:00"
            sendTimeout="00:10:00"
            openTimeout="00:10:00"
            closeTimeout="00:10:00"
            maxReceivedMessageSize="8388608"
            maxBufferSize="8388608"
            maxBufferPoolSize="8388608"
            transferMode="Buffered"
            messageEncoding="Text"
            textEncoding="utf-8"
            bypassProxyOnLocal="false"
            useDefaultWebProxy="true"
              >
          <readerQuotas maxStringContentLength="8388608"  maxBytesPerRead="32768" />
          <security mode="None" />
        </binding>

        <binding
            name="basicHttpsBinding_IDocumentRetrievalService"
            hostNameComparisonMode="StrongWildcard"
            receiveTimeout="00:10:00"
            sendTimeout="00:10:00"
            openTimeout="00:10:00"
            closeTimeout="00:10:00"
            maxReceivedMessageSize="8388608"
            maxBufferSize="8388608"
            maxBufferPoolSize="8388608"
            transferMode="Buffered"
            messageEncoding="Text"
            textEncoding="utf-8"
            bypassProxyOnLocal="false"
            useDefaultWebProxy="true"
              >
          <readerQuotas maxStringContentLength="8388608"  maxBytesPerRead="32768" />
          <security mode="Transport">
            <transport clientCredentialType="None"/>
          </security>
        </binding>

      </basicHttpBinding>

    </bindings>
  </system.serviceModel>
  <system.webServer>
    <modules runAllManagedModulesForAllRequests="true"/>
    <!--
        To browse web app root directory during debugging, set the value below to true.
        Set to false before deployment to avoid disclosing web app folder information.
      -->
    <directoryBrowse enabled="true"/>
  </system.webServer>

</configuration>
