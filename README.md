<div align="center">

  <a href="https://shobhit.net/"><img src="https://img.shields.io/badge/Website-shobhit.net-blue?style=for-the-badge&logo=google-chrome" alt="Website" /></a> <a href="https://x.com/Shobhit"><img src="https://img.shields.io/badge/Twitter-%40Shobhit-black?style=for-the-badge&logo=x" alt="Twitter" /></a> <a href="https://linkedin.com/in/geeklord/"><img src="https://img.shields.io/badge/LinkedIn-GeekLord-blue?style=for-the-badge&logo=linkedin" alt="LinkedIn" /></a> <a href="https://github.com/GeekLord/"><img src="https://img.shields.io/badge/GitHub-GeekLord-181717?style=for-the-badge&logo=github" alt="GitHub" /></a> <a href="https://g.dev/Shobhit"><img src="https://img.shields.io/badge/Google Dev-Shobhit-blue?style=for-the-badge&logo=google" alt="Google Dev" /></a>

  <img src="https://img.shields.io/badge/JavaScript-informational?style=for-the-badge&logo=javascript" alt="badge" /> <img src="https://img.shields.io/github/license/GeekLord/SurveyCTO_Image_Pair_Vote_fieldplugin?style=for-the-badge" alt="badge" /> <img src="https://img.shields.io/github/stars/GeekLord/SurveyCTO_Image_Pair_Vote_fieldplugin?style=for-the-badge&logo=github" alt="badge" /> <img src="https://img.shields.io/github/forks/GeekLord/SurveyCTO_Image_Pair_Vote_fieldplugin?style=for-the-badge&logo=github" alt="badge" /> <img src="https://img.shields.io/github/last-commit/GeekLord/SurveyCTO_Image_Pair_Vote_fieldplugin?style=for-the-badge" alt="badge" />

</div>

# Image Pair Vote (SurveyCTO field plug-in)

This custom SurveyCTO field plug-in displays two images side by side and lets the respondent choose one option by tapping the button under the image. It is designed for image-pair, post-pair, conjoint-style, A/B, or forced-choice tasks where the XLSForm already knows which two image files should be shown.

The plug-in is used on a `text` field. The stored answer can be either a numeric code (`1`, `2`, or `0`) or the selected button label.

## Repository contents

| Path | Purpose |
| --- | --- |
| `source/template.html` | SurveyCTO plug-in HTML template. |
| `source/style.css` | Styling for the two-column image layout and buttons. |
| `source/script.js` | Plug-in behavior, answer storage, image fallback handling, and metadata. |
| `image-pair-vote.fieldplugin.zip` | Packaged plug-in file to upload to SurveyCTO. |
| `sample.xlsx` | Demo XLSForm showing several ways to call the plug-in. |

## When to use it

Use this plug-in when you want a respondent to choose between two image-based options, such as:

- choosing which WhatsApp post they would share;
- comparing two ad creatives, cards, screenshots, memes, or message designs;
- running a simple A/B preference task;
- showing randomized image filenames produced by `calculate` fields or `pulldata()`.

The plug-in does not randomize stimuli by itself. Randomization should be handled in the XLSForm, then passed into the plug-in through the `left_image` and `right_image` parameters.

## XLSForm usage

Add a `text` question and set its `appearance` to `custom-image-pair-vote(...)`.

```text
custom-image-pair-vote(
  left_image='${left_filename}',
  right_image='${right_filename}',
  labels='Post A,Post B',
  top_text='Which post would you choose to share in a WhatsApp group?',
  left_text='Post A',
  right_text='Post B',
  bypass='Neither'
)
```

## Parameters

| Key | Required | Description |
| --- | --- | --- |
| `left_image` | Yes | Filename, relative path, or URL for the left image. This can be a literal filename or a reference such as `${left_filename}`. |
| `right_image` | Yes | Filename, relative path, or URL for the right image. |
| `labels` | No | Comma-separated labels for the left and right buttons. Default: `Option 1,Option 2`. |
| `top_text` | No | Text shown above the two images. |
| `left_text` | No | Text shown above the left image. |
| `right_text` | No | Text shown above the right image. |
| `bypass` | No | If provided, displays a third button below both images. Example: `Neither`, `Skip`, or `Cannot decide`. |
| `data_format` | No | Use `numeric` or omit for numeric storage. Use `string` to store selected label text. |

## Stored answer values

With the default numeric format:

| Respondent action | Stored answer |
| --- | --- |
| Selects the left image | `1` |
| Selects the right image | `2` |
| Selects the bypass button | `0` |

With `data_format='string'`, the plug-in stores the selected button label. For example, if `labels='Share,Do not share'`, selecting the left option stores `Share`. If the bypass button is selected, the bypass text is stored.

The plug-in also stores metadata with the image filenames and displayed texts joined by `|`, which can help with audit trails when images are selected dynamically.

## Examples

### Basic numeric response

```text
custom-image-pair-vote(
  left_image='HIND_NEG_01_crude_HIGH_jagran.png',
  right_image='POLI_NEG_02_journalistic_HIGH_jagran.png',
  labels='Post A,Post B',
  top_text='Which content would you choose to share?',
  left_text='Post A',
  right_text='Post B',
  bypass='Neither'
)
```

### Store labels instead of numeric codes

```text
custom-image-pair-vote(
  left_image='HIND_NEG_01_crude_HIGH_jagran.png',
  right_image='POLI_NEG_02_journalistic_HIGH_jagran.png',
  labels='Share this,Share that',
  top_text='Which message is more shareable?',
  left_text='Message 1',
  right_text='Message 2',
  bypass='Cannot decide',
  data_format='string'
)
```

### No bypass option

Omit the `bypass` parameter when respondents must choose one of the two images.

```text
custom-image-pair-vote(
  left_image='HIND_NEG_01_crude_HIGH_jagran.png',
  right_image='POLI_NEG_02_journalistic_HIGH_jagran.png',
  labels='Left image,Right image',
  top_text='Please select one image.',
  left_text='Left',
  right_text='Right'
)
```

### Filenames from calculate fields

```text
calculate | left_filename  | calculation: 'HIND_NEG_01_crude_HIGH_jagran.png'
calculate | right_filename | calculation: 'POLI_NEG_02_journalistic_HIGH_jagran.png'
text      | image_vote     | appearance: custom-image-pair-vote(left_image='${left_filename}', right_image='${right_filename}', labels='A,B', top_text='Choose one', bypass='Neither')
```

For larger studies, the calculate fields can use `pulldata()` against a CSV manifest.

## Media file notes

- Upload every referenced image with the form media.
- Filename-only values are supported. If a value such as `HIND_NEG_01_crude_HIGH_jagran.png` is passed, the plug-in first tries that filename directly and then tries `jr://images/HIND_NEG_01_crude_HIGH_jagran.png` as a SurveyCTO/ODK media fallback.
- Already resolved values such as `jr://...`, `http://...`, `https://...`, `data:...`, `file://...`, and absolute paths are used as-is.
- Avoid commas in button labels because `labels` is split on a comma.

## Demo XLSForm

`sample.xlsx` includes examples for:

- a direct numeric image-pair vote;
- storing the selected label text with `data_format='string'`;
- a forced-choice version with no bypass button;
- passing image filenames from `calculate` fields;
- running the plug-in inside a repeat group.

## Packaging

To update the packaged plug-in after editing files in `source/`, zip the contents of `source/` into `image-pair-vote.fieldplugin.zip`. The zip should contain the plug-in files at the root of the archive, not inside an extra folder.

## Limitations

- The plug-in expects exactly two button labels in the `labels` parameter.
- The question type should be `text`.
- Randomization, balancing, and manifest lookup should be implemented in the XLSForm.
