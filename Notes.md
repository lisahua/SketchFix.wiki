1. Update defects4j.build.xml to support instrument.src

<target name="instrument.src" depends="compile.tests" description="Run unit tests">
           <delete dir="${d4j.dir.classes.instrumented}"/>
     <tracer srcDir="${classes.dir}" buildpath="${d4j.home}/framework/projects/lib/Tracer.jar"  dependPath="${d4j.workdir}/build"     traceFile="${sketchFix.traceFile}" instrumentDir="${d4j.dir.classes.instrumented}"  >
        </tracer>
    </target>
    
        <target name="instrument.tests" depends="compile.tests,instrument.src" description="Run unit tests">
           <delete dir="${d4j.dir.tests.instrumented}" />
     <tracer srcDir="${d4j.workdir}/build-tests" buildpath="${d4j.home}/framework/projects/lib/Tracer.jar"  dependPath="${d4j.workdir}/build-test"     traceFile="${sketchFix.traceFile}" instrumentDir="${d4j.dir.tests.instrumented}"  >
        </tracer>
    </target>

<target name="run.dev.tests" depends="compile.tests,instrument.tests" description="Run unit tests">
        <junit printsummary="yes" haltonfailure="no" haltonerror="no" fork="no" showOutput="true">
            <classpath>
                <!-- Make sure that instrumented classes appear at the beginning of the
                     classpath -->
                 <pathelement path="${d4j.home}/framework/projects/lib/Tracer.jar" />
                <pathelement location="${d4j.dir.classes.instrumented}" />
                
                <pathelement path="${formatter.jar}" />
                <pathelement path="${cobertura.jar}" />
                
                <path refid="d4j.test.classpath"/>
            </classpath>
...
2. Update *.xml in defects4j/project/*/*.build.xml, 



<path id="d4j.test.classpath">
        <path refid="build.classpath"/>
          <pathelement location="${d4j.workdir}/.tests_instrumented"/>
        <pathelement location="${junit.jar}"/>
        <pathelement location="${classes.dir}" />
        <pathelement location="${d4j.workdir}/build-tests"/>
        
    </path>



3. Known Bug: 

1) serialize object exceptions by Jackson, third party class cannot found exception by ASM. Thus the serialization is incomplete. 

2) ignore the get() or set() methods w/wout parameters since cannot be serialized by jackson. 

3) cannot import 2 at the same time, therefore has to do two steps in preprocess--first insert imports in textual manner, then use ASTRewriter to add getter/setter

4) asm has trouble with 1.7, java 1.4 does not support annotation. Use java 6. 