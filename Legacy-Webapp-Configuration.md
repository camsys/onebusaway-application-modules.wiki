onebusaway-webapp configuration is limited to the data-sources.xml.

Included below are some optional configuration snippets.

```
<bean class="org.onebusaway.presentation.impl.configuration.PropertyConfigurationSource">
  <property name="properties">
    <props>
      <!-- <prop key="hide_home_tab"/> -->
      <!-- <prop key="hide_tools_tab"/> -->
      <!-- <prop key="hide_research_tab"/> -->
      <!-- <prop key="hide_contact_us_tab"/> -->
      <!-- <prop key="hide_settings_tab"/> -->
    </props>
  </property>
</bean>
```