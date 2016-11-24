
## An OHDSI ValueSet Instance Example - 313217-standard-concept

```xml
<ValueSet xmlns="http://hl7.org/fhir">
   <id value="313217-standard-concept"/>
   <url value="http://ohdsi.org/cdm/ValueSet/313217-standard-concept"/>
   <version value="ohdsi-cdm-v5"/>
   <name value="313217-standard-concept"/>
   <status value="active"/>
   <experimental value="true"/>
   <publisher value="Mayo Clinic Standards and Interoperability Program"/>
   <contact>
      <name value="MCSI team"/>
   </contact>
   <date value="2016-11-24T10:36:31-06:00"/>
   <description value="This is an OHDSI value set that includes a standard concept code: 313217."/>
   <compose>
      <include>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="313217"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="Clinical Finding"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/standardConcept">
               <valueString value="S"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="49436004"/>
            <display value="Atrial fibrillation"/>
         </concept>
      </include>
   </compose>
</ValueSet>


```

## An OHDSI ValueSet Instance Example - 313217-standard-concept

```xml
<ValueSet xmlns="http://hl7.org/fhir">
   <id value="313217-mapped-from"/>
   <url value="http://ohdsi.org/cdm/ValueSet/313217-mapped-from"/>
   <version value="ohdsi-cdm-v5"/>
   <name value="313217-mapped-from"/>
   <status value="active"/>
   <experimental value="true"/>
   <publisher value="Mayo Clinic Standards and Interoperability Program"/>
   <contact>
      <name value="MCSI team"/>
   </contact>
   <date value="2016-11-24T10:36:31-06:00"/>
   <description value="This is an OHDSI value set that includes all concept codes that 313217 is mapped from."/>
   <compose>
      <include>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="44821957"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="ICD9CM"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="5-dig billing code"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="427.31"/>
            <display value="Atrial fibrillation"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="2617597"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Observation"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="HCPCS"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="HCPCS"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2014-11-11"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/invalidReason">
               <valueString value="D"/>
            </extension>
            <code value="G8183"/>
            <display value="Patient with heart failure and atrial fibrillation documented to be on warfarin therapy"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45500085"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="Read"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="Read"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="G573000"/>
            <display value="Atrial fibrillation"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45576876"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="ICD10CM"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="5-char billing code"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="2006-12-30"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="I48.91"/>
            <display value="Unspecified atrial fibrillation"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45611600"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="MeSH"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="Main Heading"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="D001281"/>
            <display value="Atrial Fibrillation"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="313217"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="SNOMED"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="Clinical Finding"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/standardConcept">
               <valueString value="S"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="1970-01-01"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="49436004"/>
            <display value="Atrial fibrillation"/>
         </concept>
         <concept>
            <extension url="http://ohdsi.org/cdm/concept/conceptId">
               <valueString value="45951191"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/domainId">
               <valueString value="Condition"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/vocabularyId">
               <valueString value="CIEL"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/conceptClassId">
               <valueString value="Diagnosis"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validStartDate">
               <valueDate value="2007-11-03"/>
            </extension>
            <extension url="http://ohdsi.org/cdm/concept/validEndDate">
               <valueDate value="2099-12-31"/>
            </extension>
            <code value="148203"/>
            <display value="Atrial Fibrillation"/>
         </concept>
      </include>
   </compose>
</ValueSet>

```

