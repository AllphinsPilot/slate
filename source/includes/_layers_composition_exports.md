# Layers Composition Exports

A layers composition export holds the same data as [`GET /scenario_lists/:id/layers_composition/`](#retrieve-the-layer-composition-of-a-scenario-list), without that endpoint's size limits. Use it when the endpoint returns `422` with code `layers_composition_too_large`, or runs past the 300-second limit.

The export is written as two Parquet files:

- `rows.parquet`: the endpoint's rows, outward rows first, then inward rows, without `underlying_inward_policies`.
- `underlying_inward_policies.parquet`: the inward policies under each outward policy, one row per outward policy and inward policy.

The endpoint repeats each outward policy's list of underlying inward policies on every scenario row. That list depends only on the outward policy, not on the scenario, so the export writes it once per outward policy. To get the endpoint's shape back, join the two files on the outward policy ID (see [Rebuild the endpoint rows](#rebuild-the-endpoint-rows)).

Exports are asynchronous, like [risk exports](#risk-exports): you ask for one, then download it once it is ready. A list of a few hundred thousand rows is usually ready in a minute or two.

## Layers Composition Export Object Attributes

| Attribute       | Type     | Description                                                                                              |
| --------------- | -------- | -------------------------------------------------------------------------------------------------------- |
| `id`            | _UUID_   | Unique identifier for the export. Use it to download the result.                                          |
| `type`          | _string_ | Always `layers_composition`.                                                                              |
| `name`          | _string_ | Set by Allphins: `Layers composition export [<scenario list name>] [<date>]`.                             |
| `config`        | _json_   | What the export was asked for. See below.                                                                 |
| `status`        | _string_ | `created`, `computing`, `ready` or `error`.                                                               |
| `description`   | _string_ | Free text.                                                                                                |
| `format`        | _string_ | Always `parquet`.                                                                                         |
| `download_urls` | _list_   | Two signed URLs, one per file. Empty until `status` is `ready`. Valid for 7 days.                         |

### Config Attributes

| Attribute          | Type   | Description                                                                                 |
| ------------------ | ------ | ------------------------------------------------------------------------------------------- |
| `scenario_list_id` | _UUID_ | Required. ID of a [scenario list](#scenarios) of your active group.                          |
| `computation_date` | _date_ | `YYYY-MM-DD`. Date of the computation, as on the endpoint. Defaults to the day the export is created. |

A missing config, a scenario list that is not in your active group, or a malformed date returns a `400`.

## Start a layers composition export

```shell
curl https://api.allphins.com/api/v1/reports/
  -X POST
  -H "Content-Type: application/json"
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
  -d '{
        "type": "layers_composition",
        "config": {
          "scenario_list_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
          "computation_date": "2027-01-01"
        }
      }'
```

> The above command returns JSON structured like this:

```json
{
  "id": "eec25dfa-e9ba-4057-83b9-238e7a2a3c9d",
  "name": "Layers composition export [Per Asset Group] [2026-12-04]",
  "description": null,
  "config": {
    "scenario_list_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "computation_date": "2027-01-01"
  },
  "type": "layers_composition",
  "status": "computing",
  "download_urls": [],
  "breakdown_included": null,
  "notify": true,
  "format": "parquet"
}
```

The call returns immediately. Keep the `id`: it is the only thing you need to download the result later.

### HTTP Request

`POST https://api.allphins.com/api/v1/reports/`

### Body Arguments

| Argument | Description                                     |
| -------- | ----------------------------------------------- |
| `type`   | Must be `layers_composition`.                   |
| `config` | What to export. See *Config Attributes* above.  |

## Retrieve a layers composition export

```shell
curl https://api.allphins.com/api/v1/reports/eec25dfa-e9ba-4057-83b9-238e7a2a3c9d/
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

> Once it is ready (other fields unchanged):

```json
{
  "id": "eec25dfa-e9ba-4057-83b9-238e7a2a3c9d",
  "status": "ready",
  "download_urls": [
    "https://storage.googleapis.com/.../reports/layers_composition/eec25dfa-e9ba-4057-83b9-238e7a2a3c9d/rows.parquet?X-Goog-Algorithm=...",
    "https://storage.googleapis.com/.../reports/layers_composition/eec25dfa-e9ba-4057-83b9-238e7a2a3c9d/underlying_inward_policies.parquet?X-Goog-Algorithm=..."
  ]
}
```

Poll this endpoint until `status` is `ready`, backing off between calls: once a minute is plenty. A `status` of `error` means the export failed; start a new one, or contact support.

### HTTP Request

`GET https://api.allphins.com/api/v1/reports/:id/`

### URL Arguments

| Argument | Description                      |
| -------- | -------------------------------- |
| `id`     | The ID of the export to retrieve |

## Download the files

```shell
curl -o rows.parquet "https://storage.googleapis.com/.../rows.parquet?X-Goog-Signature=..."
curl -o underlying_inward_policies.parquet "https://storage.googleapis.com/.../underlying_inward_policies.parquet?X-Goog-Signature=..."
```

The URLs are signed and lead straight to cloud storage: no authentication header is needed on them. They expire 7 days after they were issued, and every call to `GET /reports/:id/` issues fresh ones. Tell the two files apart by the name before the `?`.

### `rows.parquet`

One row per row of the endpoint: the outward rows, then the inward rows. Do not rely on the order of the scenarios within them. The columns are the endpoint's fields, with the same meaning (see [its response](#retrieve-the-layer-composition-of-a-scenario-list)), except `underlying_inward_policies`, which is in the other file.

| Column             | Type           |
| ------------------ | -------------- |
| `scenario_id`      | _int_          |
| `scenario_name`    | _string_       |
| `cedant_name`      | _string_       |
| `portfolio_name`   | _string_       |
| `policy_id`        | _int_          |
| `policy_name`      | _string_       |
| `policy_type`      | _string_       |
| `transaction_type` | _string_       |
| `labels`           | _list[string]_ |
| `gross_loss`       | _float_        |
| `policy_loss`      | _float_        |
| `client_loss`      | _float_        |
| `status`           | _string_       |
| `reference`        | _string_       |
| `limit`            | _float_        |
| `excess`           | _float_        |
| `share`            | _float_        |

### `underlying_inward_policies.parquet`

One row per outward policy and inward policy it covers. These are the entries of the endpoint's `underlying_inward_policies`, in the same order.

| Column              | Type           | Description                                                                 |
| ------------------- | -------------- | --------------------------------------------------------------------------- |
| `outward_policy_id` | _int_          | The outward policy. Matches `policy_id` on the outward rows of `rows.parquet`. |
| `policy_id`         | _int_          | The inward policy the outward policy covers.                                |
| `type`              | _string_       | Its policy type.                                                            |
| `labels`            | _list[string]_ | Its label names.                                                            |

## Rebuild the endpoint rows

```python
import pandas as pd

rows = pd.read_parquet("rows.parquet")
underlying = pd.read_parquet("underlying_inward_policies.parquet")

# One list of {policy_id, type, labels} per outward policy
list_by_outward_policy_id = {
    outward_policy_id: [
        {"policy_id": policy_id, "type": policy_type, "labels": list(labels)}
        for policy_id, policy_type, labels in group[["policy_id", "type", "labels"]].itertuples(index=False)
    ]
    for outward_policy_id, group in underlying.groupby("outward_policy_id", sort=False)
}

# Outward rows get their outward policy's list, inward rows an empty one
rows["underlying_inward_policies"] = [
    list_by_outward_policy_id.get(policy_id, []) if transaction_type == "outward" else []
    for policy_id, transaction_type in zip(rows["policy_id"], rows["transaction_type"])
]
```

> `rows` now holds the endpoint's rows, each with its `underlying_inward_policies`.

The two files join on the outward policy ID: `policy_id` on the outward rows of `rows.parquet`, `outward_policy_id` in `underlying_inward_policies.parquet`. An outward policy that covers no inward policy has no row in `underlying_inward_policies.parquet`, and its list is empty. Inward rows always have an empty list.

Most analyses do not need the list on every row. Group or filter `underlying_inward_policies.parquet` by `outward_policy_id`, and join only where you need it.
