# AI Restyler

::: info Experimental
The AI Restyler plugin is currently experimental. Test your chosen styles before using them at an event.
:::

Turn a photo into a clay figure, comic panel or pencil sketch. You can offer styles in the gallery or apply one automatically when a guest takes a photo.

<figure>
  <div style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px">
    <img data-zoomable src="./assets/clay.jpg" alt="Clay figure style preview">
    <img data-zoomable src="./assets/comic.jpg" alt="Comic style preview">
    <img data-zoomable src="./assets/pencil-sketch.jpg" alt="Pencil sketch style preview">
  </div>
  <figcaption>Sample previews included with the plugin. Browsing these samples doesn't send a photo to a provider.</figcaption>
</figure>

## Try a built-in style

1. Open **Admin Center → Configuration → AI Style Filter**. Under **Common**, turn on **Enabled**.
2. Under **Provider**, choose a cloud service and enter its **API Key**, or [connect ComfyUI](#connect-comfyui). Cloud services receive the photo and any reference images and may charge for each request. Inform guests before using them.
3. In **Common → Model**, select a model supported by your provider. For a first cloud test, keep **Nano Banana** selected.
4. Turn on **Offer to Users** under **Common** and for at least one entry under **Styles**. Save the settings.
5. Take a test photo, open it in the gallery and choose a style from the filters. Apply it and check the result. If the filter button is missing, check **App → User Interface → Show Filters in Gallery**.

| Provider | Models supported by the plugin |
| --- | --- |
| Replicate or fal.ai | Nano Banana, FLUX.1 Kontext Pro |
| Runware | Nano Banana (2.1), FLUX.1 Kontext Pro, FLUX.2 [klein] 9B KV |
| ComfyUI | Your workflow selects the model. The app's model setting affects prompt additions. |

## Create a style

Add an entry under **Styles**. Use a unique **ID** with lowercase letters, digits, hyphens or underscores. Actions refer to the ID, so keep it stable when you rename the style.

| Field | Example |
| --- | --- |
| ID | `paper-cut` |
| Name | Paper cutout |
| Prompt | Recreate this photo as a layered paper cutout. Keep the same people, expressions and poses. Use textured paper, soft shadows and a pale blue background. |

Upload optional images to `userdata/` through **Admin Center → Files**.

- **Preview Image** shows guests a sample in the filter picker. If you leave it empty, the plugin looks for a bundled sample matching the style ID.
- **Reference Images** guide the model. Choose up to three JPEG, PNG or WebP files. For cloud processing, use Nano Banana or FLUX.2 [klein] 9B KV. FLUX.1 Kontext Pro doesn't support references.

Save the style. To apply it automatically, open **Configuration → App → Actions**, edit a single-image action and select the style as its image filter. Turn off **Offer to Users** for that style if it should be available only through actions.

The plugin caches results locally. Reprocessing an identical request can reuse the result. Changing the photo, prompt or reference images can trigger a new request.

## Connect ComfyUI

1. Start ComfyUI and test an image-to-image workflow that ends in a **Save Image** node. The plugin reads the first output image.
2. Export the workflow in **API format**. In the exported JSON, replace the relevant input values with the placeholders below. Keep the quotation marks around each placeholder.
3. Upload the JSON file to `userdata/`. Under **Provider**, choose **ComfyUI (local)**, select the **Workflow File** and set **Base URL**. The default `http://127.0.0.1:8188` assumes ComfyUI runs on the photobooth computer.
4. Save and apply a style to a test photo. If processing fails, check **Admin Center → Logs** for a missing workflow, input or output image.

| Input in the workflow | Value in the exported JSON |
| --- | --- |
| Load Image filename | <code v-pre>"{{image}}"</code> |
| Positive prompt | <code v-pre>"{{prompt}}"</code> |
| Optional negative prompt | <code v-pre>"{{negative_prompt}}"</code> |
| Optional seed | <code v-pre>"{{seed}}"</code> |
| Optional reference image filenames | <code v-pre>"{{reference_1}}"</code>, <code v-pre>"{{reference_2}}"</code>, <code v-pre>"{{reference_3}}"</code> |

Use only the reference inputs every style in this workflow supplies. For example, if the workflow contains <code v-pre>{{reference_2}}</code>, a style with just one reference image will fail.
