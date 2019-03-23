Many shaders require data from the game, such as the current time, the model position, etc. This is known as **Shader Data**, and it is one of the most useful features in shader creating. Using it is quite easy: you just need to declare it in the shader code, preceded by `extern uniform`. For example:

```hlsl
extern uniform float4 skinWeigts;
```

When the game sees your code requires data, it will send it to the shader. Keep in mind that not all data is always available: for example, using `cliffColor` will give unexpected results if you are in the editor and there is no planet.

Note: in Shader Builders, shader data goes in the `declareCode` block.

## Available Shader Data

Below is a list of al the shader data used by Spore. There might be more variables that haven't been found/documented yet. Most of them also have the variable type, but some others don't; in those cases, you might need to find a shader that uses them to know their correct type.

```hlsl
float4 skinWeights;
```

***

```hlsl
float4 SkinBones[192];
```

***

```hlsl
float4x4 modelToClip;
```

***

```hlsl
float4x3 modelToCamera;
```

***

```hlsl
float4x3 modelToWorld;
```

***

```hlsl
float4x4 worldToClip;
```

***

```hlsl
float4x3 cameraToWorld;
```

***

```hlsl
float4x3 worldToCamera;
```

***

```hlsl
float4x4 worldToClipTranspose;
```

***

```hlsl
float3x4 cameraToWorldTranspose;
```

***

```hlsl
float3x3 worldToCameraTranspose;
```

***

```hlsl
float4x4 cameraToClip;
```

***

```hlsl
float4 lightPosModel;
```

***

```hlsl
lightDirCamera;
```

***

```hlsl
float4 worldCameraPosition;
```

***

```hlsl
float4 worldCameraDirection;
```

***

```hlsl
float4 materialColor;
```

***

```hlsl
float4 ambient;
```

***

```hlsl
float time;
```

***

```hlsl
float pulse;
```

***

```hlsl
float4x3 worldToModel;
```

***

```hlsl
float4 objectTypeColor;
```

***

```hlsl
float4 frameInfo;
```

***

```hlsl
float4 screenInfo;
```

***

```hlsl
struct 
{
	float4 mFrequencyMag;
	float mTime;
} mNoiseScale;
```

***

```hlsl
half4 customParams[2];
float4 customParams[16];
```
The amount of custom params available depends on the shader.

***

```hlsl
float4x3 geomToRTT;
```

***

```hlsl
float4x4 geomToRTTViewTrans;
```

***

```hlsl
float4 tintParams;
```

***

```hlsl
float4 region;
```

***

```hlsl
float4 materialParams;
```

***

```hlsl
float4 uvTweak;
```

***

```hlsl
float4 editorColors[2];
```

***

```hlsl
struct 
{ 
	float4 mColor1; 
	float4 mColor2; 
	float4 mParams; 
} editorColors;
```

***

```hlsl
struct 
{ 
	float4 mDir; 
	float4 mColor; 
} dirLightsWorld[4];
```

***

```hlsl
dirLightsModel;
```

***

```hlsl
float4 sunDirAndCelStrength;
```

***

```hlsl
float4 shCoeffs[16];
float4 lightingInfoCoeffs[9];
```
Sometimes less, sometimes more.

***

```hlsl
float cameraDistance;
```

***

```hlsl
float4 bakedPaint[2];
```

***

```hlsl
float4 uvSubRect;
```

***

```hlsl
float4 mousePosition;
```

***

```hlsl
float4 expandAmount;
```

***

```hlsl
half4 cameraParams[1];
float4 cameraParams;
```

***

```hlsl
struct
{
	float4 mRangeAndStrength;
	float4 mShadowDir;
	float4 mNestInfo;
	float4x4 mWorldToShadowClip;
	float4x3 mWorldToShadowCamera;
} shadowMapInfo;
```

***

```hlsl
float4 foggingCPU;
```

***

```hlsl
float4 patchLocation;
```

***

```hlsl
float4x4 clipToWorld;
```

***

```hlsl
float4x4 clipToCamera;
```

***

```hlsl
float4 identityColor;
```

***

```hlsl
struct 
{ 
	float4x4 pcaBasis0;
	float4x4 pcaBasis1;
	float4x4 pcaBasis2;
	float4x4 pcaBasis3;
	float4 pcaMean;
} pcaTexture;
```

***

```hlsl
float4 rolloverRegion;
```

***

```hlsl
float4 renderDepth;
```

***

```hlsl
float4 terrainTint;
```

***

```hlsl
struct
{
	float4 mColorAlpha;
	row_major float4x4 mTransform;
	float4 mClipRect;
} utfWin[16];
```

***

```hlsl
float4 deadTerrainTint;
```

***

```hlsl
float4 cellStage;
```

***

```hlsl
terrainBrushFilterKernel;
```

***

```hlsl
float4 terraformValues;
```

***

```hlsl
float4x3 worldToPatch;
```

***

```hlsl
float4x4 terrainBrushCubeMapRot;
```

***

```hlsl
struct
{
	float4 mBrushValues;
	float4 mInnerParams;
	float4 mEpsilonValue;
	float4 mXForm;
} terrainSynthParams;
```

***

```hlsl
float4 debugPSColor;
```

***

```hlsl
float4 gameInfo;
```

***

```hlsl
struct
{
	float4 envelope;
	float4 values2;
	float4 values3;
} ramp;
```

***

```hlsl
float4 sunDir;
```

***

```hlsl
struct
{
	float4 vSunDir;
	float4 nightLightTint;
	float4 nightLightColor;
	float4 duskLightColor;
	float4 dayLightColor;
	float4 nightShadowColor;
	float4 duskShadowColor;
	float4 dayShadowColor;
	float4 duskDawnStartEnd;
} terrainLighting;
```

***

```hlsl
float4 tramp[8];
```

***

```hlsl
float4 beachColor;
```

***

```hlsl
float4 cliffColor;
```

***

```hlsl
float4x4 viewTransform;
```

***

```hlsl
float4 minWater[2];
```

***

```hlsl
float4 worldCameraNormal;
```

***

```hlsl
struct
{
	float4x4 worldViewProjection;
	float4 QuadFaceUVXform;
	float4 QuadMorphValue;
	float4 QuadFaceElemMap;
	float4 QuadFaceSignMap;
	float4 QuadFaceXForm[3];
} terrainTransform;
```

***

```hlsl
struct
{
	float4 DecalColorTint;
	float4 dirScaleU;
	float4 dirScaleV;
} decalState;
```

***

```hlsl
struct
{
	float4 vSunDir;
	float4 waterColor;
	float4 innerParms;
	float4 vCamPos;
	float4 sphereParms;
	float4 camParms;
	float4 illumParms;
	float4 fogParms;
	float4 nightLightTint;
	float4 nightLightColor;
	float4 duskLightColor;
	float4 dayLightColor;
	float4 nightShadowColor;
	float4 duskShadowColor;
	float4 dayShadowColor;
	float4 duskDawnStartEnd;
	float4x4 viewTransform;
} terrainState;
```