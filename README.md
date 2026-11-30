# Fisheries Data Explorer

**A web application for retrieving, reviewing and exporting Global Fishing Watch fishing-effort data for offline research.**

[Open the application](https://fisheriesdataexplorer.streamlit.app/) · [View the source code](https://github.com/corneliusdugu/fisheries-data-explorer)

Fisheries Data Explorer was developed as part of the Interdisciplinary Team Project at Robert Gordon University. The application supports researchers who need a straightforward way to obtain fishing-activity datasets without writing API requests or data-processing scripts. It provides geographical and temporal controls, a tabular preview, an interactive heatmap and downloadable research files.

> **Data scope:** The application retrieves **AIS-derived apparent fishing effort** from the Global Fishing Watch public API. It does **not** retrieve restricted Vessel Monitoring System (VMS) records, individual vessel GPS tracks or measured fish catches.

## Contents

- [Using the application](#using-the-application)
- [Downloads and data interpretation](#downloads-and-data-interpretation)
- [Technical overview](#technical-overview)
- [Run locally](#run-locally)
- [Streamlit Community Cloud deployment](#streamlit-community-cloud-deployment)
- [Limitations](#limitations)
- [Project team and acknowledgements](#project-team-and-acknowledgements)

## Using the application

The application is available at **https://fisheriesdataexplorer.streamlit.app/**. A local installation is not required for ordinary use.

1. **Choose an Exclusive Economic Zone (EEZ).** Search the geographical area list and select the region of interest, such as Norway. The list is loaded from Global Fishing Watch.
2. **Optionally restrict the coordinates.** Enable *Restrict EEZ by latitude and longitude* and specify the minimum and maximum latitude and longitude in decimal degrees. This filters returned grid-cell centres within the selected EEZ; it is not an exact polygon crop and does not reduce the original API request size.
3. **Set the reporting period.** Choose a start date and end date. Both dates are included in the requested reporting period.
4. **Choose geographical detail.** Select **Low (0.1°)**, **High (0.01°)** or **Custom**. For a custom grid, enter a supported size in degrees, such as **0.5°**. Custom resolution aggregates source data locally from the Low-resolution grid; it does not increase the precision of the source data.
5. **Choose a time interval.** Select **Daily**, **Monthly** or **Yearly**, depending on the intended analysis.
6. **Optionally request worldwide statistics.** Enable the worldwide summary checkbox if a separate global aggregate CSV is needed.
7. **Retrieve fishing data.** Select **Retrieve fishing data** and wait for the request to complete. Larger requests, particularly High-resolution Daily queries over long periods, may take longer or fail due to API or resource limits.
8. **Review the results.** Check the record count, data preview, country and vessel flag fields, and interactive fishing-activity heatmap. Pan and zoom to explore the mapped distribution.
9. **Download your files.** Export the complete regional CSV, optional worldwide summary CSV and research metadata JSON for offline analysis.

The on-screen table shows only the first ten rows. The **regional CSV contains the complete returned dataset** after any requested coordinate filtering, custom aggregation and empty-column removal.

### Understanding the map

The heatmap uses reported fishing hours as weights at the retrieved grid locations. Warmer colours indicate relatively stronger displayed activity. The colours are **relative to the visualisation**, not fixed fishing-hour thresholds, and the map is not an area-normalised density estimate. The downloaded CSV, rather than the heatmap, should be used for quantitative research calculations.

## Downloads and data interpretation

| File | Contents | Intended use |
| --- | --- | --- |
| **Regional CSV** | Fishing-effort observations for the selected EEZ, period and resolution, including applicable spatial coordinates, gear, vessel flag and reported hours. | Offline analysis in Excel, Python, R or other research software. |
| **Worldwide summary CSV** (optional) | Aggregate worldwide activity hours, vessel counts and flag counts for the chosen reporting period. | High-level contextual reference, not a matching grid-level dataset. |
| **Research metadata JSON** | Query settings, retrieval timestamp, processing methods, quality checks, removed columns and interpretation limitations. | Documentation and reproducibility of an exported dataset. |

### Country fields and geographical precision

- **`eez_country`** identifies the EEZ selected from Global Fishing Watch. Depending on the reference label, this may refer to a territory or another named maritime area rather than a sovereign state.
- **`flag`** is the vessel's reported flag code, where available. It is **not** necessarily the country governing the selected EEZ.
- **`flag_country`** is the readable country name mapped from the flag code. Unknown or unmapped codes are identified rather than replaced with a guessed nationality.
- **`lat` and `lon`** identify source or calculated grid-cell locations, **not precise vessel positions**. The application retains the numerical precision supplied by the source, but cannot recover coordinates more detailed than the selected source grid. Custom grids use calculated cell centres.

The application removes columns containing only missing values or common textual null placeholders. It retains partially populated columns and does not remove rows during this cleaning step. Duplicate rows are reported for review rather than silently deleted.

### Regional and worldwide statistics

The regional fishing-effort records and worldwide statistics come from **different Global Fishing Watch API endpoints and aggregation methods**. Although the requested dataset and dates are aligned, their measurement definitions and overlap have not been independently validated as directly comparable. **Do not calculate or report a verified regional percentage of worldwide fishing effort by dividing these values without additional methodological checks.** Worldwide vessel and flag counts are distinct counts and must not be added across regional grid rows.

## Technical overview

| Component | Technology | Purpose |
| --- | --- | --- |
| Web interface | Python, Streamlit | Interactive selection controls, results and downloads |
| Fishing activity source | Global Fishing Watch API and Python client | EEZ references and AIS-derived regional fishing-effort reports |
| Data processing | Pandas | Coordinate filtering, grid aggregation, cleaning and exports |
| Country names | pycountry | Readable vessel flag-country labels |
| Interactive map | PyDeck | Fishing-hours-weighted geographical heatmap |
| Deployment | Streamlit Community Cloud | Public web access from the GitHub repository |

The regional API request groups apparent fishing effort by **vessel flag and gear type**. Custom grid processing sums fishing hours by date, flag, gear and calculated grid cell. It does not sum vessel counts, because doing so could double-count vessels.

The API token is read from the Streamlit secret named `GFW_API_TOKEN`. Credentials are never intended to be committed to Git.

## Run locally

### Prerequisites

- Python 3 and `pip`
- Internet access
- A valid Global Fishing Watch API token with access to the required public datasets

### Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/corneliusdugu/fisheries-data-explorer.git
cd fisheries-data-explorer
```

Create and activate a virtual environment. On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows (PowerShell):

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Create a local secret file at `.streamlit/secrets.toml`:

```toml
GFW_API_TOKEN = "replace-with-your-own-token"
```

Replace the placeholder with your own token. **Do not commit or share this file.** The project's `.gitignore` should continue to exclude local secrets.

Start the application:

```bash
python -m streamlit run app.py
```

Streamlit will display the local URL in your terminal, typically `http://localhost:8501`.

### Common issues

| Issue | Suggested check |
| --- | --- |
| `ModuleNotFoundError` | Activate the intended virtual environment and reinstall `requirements.txt`. |
| Missing `GFW_API_TOKEN` | Confirm the name and TOML format in `.streamlit/secrets.toml`, or in cloud application secrets. |
| EEZ list or data request fails | Check internet access, token permissions and the Global Fishing Watch API service. |
| High-resolution request is slow | Reduce the reporting period, choose Low resolution or narrow the intended analysis. Note that local coordinate filtering does not shorten the upstream API request. |
| Heatmap does not display | Check the browser's WebGL support and internet connectivity. The CSV export remains available when valid tabular results exist. |

## Streamlit Community Cloud deployment

The public deployment uses the GitHub repository's `main` branch.

1. Connect the repository to Streamlit Community Cloud and select `app.py` as the entry point.
2. Ensure `requirements.txt` is present at the repository root so dependencies are installed automatically.
3. In the deployment's **Settings → Secrets** section, configure `GFW_API_TOKEN` using the same TOML key as the local setup.
4. Deploy or reboot the application and test a small regional request, the heatmap and CSV export.

The version-controlled `.streamlit/config.toml` supplies the application's visual theme. **Never add the real API token to `app.py`, the README, Git history or an issue report.**

## Limitations

The results should be interpreted with the following qualifications:

- **AIS coverage is incomplete.** Some vessels do not transmit usable AIS data; Global Fishing Watch apparent fishing effort is an estimate based on transmissions and classification algorithms.
- **VMS is not included.** Access to restricted VMS data would require an appropriately authorised source and a separate implementation.
- **Coordinates are grid locations.** Low and High resolutions represent 0.1° and 0.01° source grids; neither returns an individual vessel's exact location.
- **Coordinate bounds select grid centres.** They operate locally on EEZ results; cells overlapping a boundary are not clipped geometrically. Bounding boxes crossing the antimeridian are not supported.
- **Custom grids are derived outputs.** They sum reported hours into larger grid cells and may place calculated cell centres outside a coordinate filter's input bounds.
- **The worldwide summary is not a row-level comparison dataset.** It should not be treated as directly equivalent to regional grid observations without methodological validation.
- **The requested dataset uses the `latest` alias.** Underlying data versions may change over time; record the retrieval timestamp and consult the current GFW documentation when reproducing results.

For definitions, dataset availability, licensing and attribution requirements, consult the [Global Fishing Watch API documentation](https://globalfishingwatch.org/our-apis/documentation/).

## Project team and acknowledgements

Developed for the **Interdisciplinary Team Project (CM3130)** at **Robert Gordon University**, in collaboration with fisheries research clients **Eleanor and Lee**.

| Team member | Development contribution |
| --- | --- |
| Cornelius | Custom numerical spatial resolution |
| Nickey | Coordinate-based geographical filtering |
| Owen | Dataset cleaning and quality improvements |
| Cameron | Coordinate precision and vessel country identification |
| Frederick | Interactive fishing-activity heatmap |

The project incorporates requirements and feedback gathered through client reviews. Source data and the underlying fisheries activity methodology are provided by **Global Fishing Watch**; this application is an independent student project and is not an official Global Fishing Watch product.

---

**Application:** https://fisheriesdataexplorer.streamlit.app/  
**Repository:** https://github.com/corneliusdugu/fisheries-data-explorer
