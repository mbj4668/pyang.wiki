<?xml version="1.0" encoding="UTF-8"?>
<module name="ex-json"
        xmlns="urn:ietf:params:xml:ns:yang:yin:1"
        xmlns:ej="http://example.com/ex-json"
        xmlns:inet="urn:ietf:params:xml:ns:yang:ietf-inet-types">
  <namespace uri="http://example.com/ex-json"/>
  <prefix value="ej"/>
  <import module="ietf-inet-types">
    <prefix value="inet"/>
  </import>
  <container name="top">
    <list name="address">
      <key value="seqno"/>
      <leaf name="seqno">
        <type name="uint8"/>
      </leaf>
      <leaf name="ip">
        <type name="inet:ip-address"/>
        <mandatory value="true"/>
      </leaf>
    </list>
    <container name="phases">
      <typedef name="angle">
        <type name="decimal64">
          <fraction-digits value="2"/>
        </type>
        <units name="radians"/>
      </typedef>
      <leaf name="max-phase">
        <default value="6.28"/>
        <type name="angle"/>
      </leaf>
      <leaf-list name="phase">
        <type name="angle"/>
        <must condition=". &lt;= ../max-phase"/>
        <min-elements value="1"/>
      </leaf-list>
    </container>
  </container>
</module>
