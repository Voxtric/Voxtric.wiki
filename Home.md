<h1>Naming</h1>

<h2>Local/Public Variables</h2>

Local/Public variables will be Camel Case. For example `myVar`.
	

<h2>Private variables</h2>

Private and protected variables will be Camel Case with an `m_` in front. For example: `m_myVar`.

<h2>Functions</h2>

Functions (all of them) are also Camel Case. For example: `myFunc()`.

<h2>Classes</h2>

Class names will be Pascal Case. For example: `MyClass`.

<h2>Constants</h2>

Constants are all caps, separated by underscores. For example: `MY_CONSTANT`.

<h2>Enums</h2>

Enum names are Pascal case, and values are written like constants. We use enum classes instead of just enums.
<code>
    
    //For small enums (5 elements or fewer)
    enum class MyEnum {  ENUM_1, ENUM_2 };
    
    //For large enums
    enum MyEnum {  
        ENUM_1, 
        ENUM_2,
        ...
    };

    //Then to call an enum, you use
    MyEnum::ENUM_1;
</code>

<br>
If you have to use them, enum constants should be prefixed by a common type name.
<code>
    
    enum Jersey {
        JERSEY_HOME,
        JERSEY_AWAY,
        JERSEY_ALTERNATE
    };
</code>

<h2>Switch blocks</h2>

Switch blocks should be organized with the following indentation. They should also attempt to use default whenever possible.
<code>
    
    switch (value) {
    case 0:
    case 1:
        // Code
        break;
    case 2:
        // Code
        break;
    default:
        // Code
        break;
    }
</code>

<h2>Pointers and references</h2>

C++ pointers and references should have their reference symbol next to the type rather than to the name.
<code>
    
    float* savePercentages; 
    // NOT: float *savePercentages; or float * savePercentages; 
    
    int& numCups;   
    // NOT: int &numCups; or int & numCups;
    Object Name
    
    The name of the object is implicit, and should be avoided in a method name.

    puck.getDensity();    // NOT: puck.getPuckDensity();
</code>

<h2>Terms get/set</h2>

The terms get/set may be used where an attribute is accessed directly.
<code>
    
    player.getNumber();  
    player.setNumber(number);  
    stick.getFlex();
    stick.setFlex(flex);
</code>

<h2>Term <code>init</code></h2>

The term init should be used where an object or a concept is established.
<code>
    
    rink.initPaintedLines();  
    video.initOnScreenScore();
</code>

<h2>Variables representing GUI components</h2>

Variables representing GUI components should be suffixed by the component type name. For example: `scoreboardText`, `mainWindow`, `fileMenu`.

<h2>Iterator variables</h2>

Iterator variables should be called `i`, `j`, `k` ect or `y`, `z`, `x`, depending on how they are used.
<code>
    
    //iterating through an array
    for (int i = 0; i < numGoals); i++) {
        goals[i].playVideo();
    }
    //Iterating through a chunk
    for (int y = 0; y < CHUNK_WIDTH; y++) {
        for (int z = 0; z< CHUNK_WIDTH; z++) {
            for (int x = 0; x < CHUNK_WIDTH; x++) {
            …
</code>

<h2>Prefix <code>is</code></h2>

The prefix is should be used for boolean variables and methods. For example: `isGoodGoal`, `isRetired`, `isWinningTeam`. Occasionally the `has`, `can`, `should`, `in`, and `want` prefixes will be better choices.

<h2>Complement names</h2>

Complement names must be used for complement operations `get/set`, `add/remove`, `create/destroy`, `start/stop`.

<h2>Abbreviations</h2>

Abbreviations in names should be avoided.
<code>
    
    computeGoalsAgainstAverage();  // NOT: compGlsAgstAvg(); 
</code>

<h2>Naming pointers</h2>

Naming pointers specifically should be avoided.
<code>
    
    Puck* puck; // NOT: Puck* puckPtr;
</code>

<h2>Boolean variable names</h2>

Negated boolean variable must be avoided.
<code>
    
    bool isRetired; // NOT: isNotRetired or isNotPlaying
</code>

<h2>Includes</h2>

In header files, use minimal includes and forward declaration if possible. In source files, includes should be laid out in the following block order, and A-Z within blocks (except for the first two includes):
<code>
    
    #include "stdafx.h"
    #include "HeaderForMyFileIfItExists.h"
    
    #include <systemfiles>
    #include <standardfiles.h>
    
    #include <ThirdParty/dependencies.h>
    #include <ExternalProjectReferences.h>
    
    #include "MyProjectFiles.h"
</code>

<h2>Macros</h2>

macros should be all caps separated by `_`.

<h2>Engine Header Files</h2>

Header files should be surrounded by the following code on creation:
<code>
    
    //
    // $FILE_BASE$.$FILE_EXT$
    // VGD Engine
    //
    // Created by YOURNAME on $DAY$ $MONTHNAME$ $YEAR$
    //
    
    /*! \file $FILE_BASE$.$FILE_EXT$
     * @brief $end$ SHORTDESCRIPTION
     */
    
    #pragma once

    // FILE CODE
</code>

<h2>.hpp files</h2>

Files that have implementation such as files for template code should be .hpp instead of .h

<h2>.inl files</h2>

.inl files can be used to separate implementation from the header for template .hpp files. They should be included at the bottom of the .hpp file and can never be included anywhere else. They don't need include guards.

<h2>Namespaces</h2>

Namespaces are lower case.

<h2>TODO</h2>

TODO's should follow Google style guide.
<code>
    
    //TODO(YOURNAME): ...
</code>

The name is not an assignment, it merely shows who created the TODO so other programmers can know without needing to check blame.

<h2>Files</h2>

Source code is PascalCase, whilst data files are snake_case.

<h2>Directories</h2>

Directories are snake_case.