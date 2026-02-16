🌊 Water Quality Analysis Using Remote Sensing – Turbidity Mapping 🛰️

I developed this turbidity map for the coastal regions of Gujarat (India) and Sindh (Pakistan) using Google Earth Engine (GEE) and the Sentinel-2 Surface Reflectance Harmonized dataset: 
ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")

The map highlights spatial variations in water turbidity and sediment load, providing valuable insights for coastal ecosystem monitoring, marine health, and environmental planning.

📍 Key Observations:
- High turbidity detected near Kori Creek and the Indus Delta
- Lower turbidity levels observed in offshore regions

- 
/**** Start of imports. If edited, may not auto-convert in the playground. ****/
var AOI = 
    /* color: #d63000 */
    /* shown: false */
    ee.Geometry.Polygon(
        [[[66.49737166565504, 24.909260820010687],
          [66.62371443909254, 24.73476193857607],
          [67.10487489810808, 24.26159644006943],
          [67.49175211458875, 23.839512387589288],
          [68.14704044253688, 23.464649448992407],
          [68.72107608706813, 23.119034377655204],
          [68.82269962222438, 23.41425071694092],
          [68.8867843108918, 23.860437946577555],
          [68.64880880875972, 24.025203838456598],
          [68.36041769547847, 24.145561886732683],
          [67.99384975191747, 24.1524999431626],
          [67.752726056458, 24.426130988885568],
          [67.71702049005175, 24.76327892231742],
          [67.445108868958, 25.129357294543933],
          [66.62937400567675, 24.985048212235576]]]),
    imageVisParam = {"opacity":1,"bands":["NDTI"],"min":-0.3246813456714153,"max":0.04022048071026802,"palette":["0000ff","008000","ffff00","ffa500","ff0000","ffffff"]};
/***** End of imports. If edited, may not auto-convert in the playground. *****/

// Add Sentinel 2 Image Collection and Filter

var sentinelimage = ee.ImageCollection("COPERNICUS/S2_SR_HARMONIZED")
  .select(['B3', 'B4', 'B8'])
  .filterDate('2023-01-01', '2023-12-31')
  .filterBounds(AOI)
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 10))
  .median()
  .multiply(0.0001);

//NDWI Calculation

var ndwi = sentinelimage.normalizedDifference(['B3', 'B8']).rename("NDWI")

//create a binary raster (Set a Threshold on NDWI to Detect Water Areas)

var watermask = ndwi.gt(0).rename('watermask')

//NDTI Calculation

var ndti = sentinelimage.normalizedDifference(['B4', 'B3']).rename("NDTI")

//Clip NDTI from water mask

var clipndti = ndti.updateMask(watermask)

Map.addLayer(clipndti.clip(AOI), {
  palette: ['blue','green','yellow','orange','red']
  }, 'clipndti' , false)
