Prototype
=========

Small prototype for how the ranks could be defined and interpreted. Could store as a csv file associated with the data.

[Experiment_rank_opinions.py](https://github.com/user-attachments/files/22678293/Experiment_rank_opinions.py)

```
from pandas import Timestamp


def combine_rank(start, end, ranks):
    """
    Combine ranking information into one linear set of conditions.

    The ranks input should contain a list of conditions.
    Each condition within should be formatted as:
    {"start": start, "end": end, "keys": related_keys}

    e.g.
    [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
     {"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]    

    The order of preference assumes the later conditions supercede
    the earlier ones.

    Args:
        start: Start date of combined datasets (Timestamp)
        end: End date of combined datasets (Timestamp)
        ranks: Currently a list of conditions (dictionary)

    Returns:
        List(dict) : Returns list containing ranking conditions in the
                     same format as the ranks input

    # TODO: Add open end (and start?) - allow None input.
    """

    # Reverse input ranks - assume last is the most important
    rank_list = ranks[:]
    rank_list.reverse()

    # Add entry which covers whole timerange
    rank_list.append({"start": start, "end": end, "keys": None})

    # Create an output list of combined conditions
    combined_rank = []

    # Initalise date as start and exit once date has reached the end value
    date = start
    while date < end:
        opinion = {}
        
        # Store previous values on each loop for use when checking
        # - tuples of start and end so this can be sorted
        rank_range = []
        for rank_opinion in rank_list:
            current_start = rank_opinion["start"]
            current_end = rank_opinion["end"]

            # Evaluate current condition
            if current_start <= date and current_end > date:
                # If current condition covers the date set the start of our range
                opinion["start"] = date

                # To evaluate where the end of the range is, we need to look at the
                # previous (more important) levels
                # Sort our list of previous conditions by the start date
                rank_range.sort(key=lambda tup: tup[0])
                for prev_start, prev_end in rank_range:
                    # If a higher level range overlaps this one and the
                    # date is within this range - cut off this range at the
                    # start of the overlapping one.
                    if prev_start < current_end and date < prev_end:
                        opinion["end"] = prev_start
                        date = prev_start
                        break
                else:
                    # Otherwise set the end of this date range to the end of
                    # this condition.
                    opinion["end"] = current_end
                    date = current_end

                opinion["keys"] = rank_opinion["keys"] 
                rank_range.append((current_start, current_end))
                break
            
            # Add the start and end values to be used in the next iteration
            # of this loop.
            rank_range.append((current_start, current_end))

        else:
            date = end

        combined_rank.append(opinion)
    
    return combined_rank


def plot_rank_stack(start, end, ranks, title=None, include_combined=False, save_fig=False, output_name=None):

    import matplotlib.pyplot as plt

    rank_list = ranks[:]

    all_keys = [str(rank_opinion["keys"]) for rank_opinion in rank_list]  # See if you can make this unique
    key_colours = {key: f"C{i}" for i, key in enumerate(all_keys)}
    key_colours["None"] = "0.5"

    if include_combined:
        combined_rank = combine_rank(start, end, ranks)
        rank_list.append(combined_rank)

    rank_list.reverse()

    # Add entry which covers whole timerange
    full_range = {"start": start, "end": end, "keys":None}
    rank_list.append(full_range)

    fig, ax = plt.subplots(figsize=(6, 3), layout="constrained")

    y_ticks = []
    y_tick_labels = []

    num_conditions = len(rank_list)
    for i, rank_opinion in enumerate(rank_list):

        y_position = num_conditions - i
        y = [y_position, y_position]
        if i == (num_conditions-1):
            linestyle = ":"
        else:
            linestyle = "-"

        y_ticks.append(y_position)

        if include_combined and i == 0:
            for rank_section in rank_opinion:
                start = rank_section["start"]
                end = rank_section["end"]
                key_values = str(rank_section["keys"])
                colour = key_colours[key_values]

                ax.plot([start, end], y, marker="|", color=colour, linestyle=linestyle, linewidth=3)
            y_tick_labels.append("Ranks combined")
        else:
            start = rank_opinion["start"]
            end = rank_opinion["end"]
            key_values = str(rank_opinion["keys"])
            colour = key_colours[key_values]

            ax.plot([start, end], y, marker="|", color=colour, linestyle=linestyle)
            
            if key_values != "None":
                y_tick_labels.append(key_values)
            else:
                y_tick_labels.append("Overall date range")

    ax.tick_params(axis='x', labelrotation=45)
    ax.set_yticks(y_ticks, labels = y_tick_labels)

    if title:
        ax.set_title(title)

    if save_fig:
        if output_name is None:
            output_name = "rank_stack.png"
        print(f"Saving to file: {output_name}")
        fig.savefig(output_name)
    else:
        fig.show()
```

Scenario 1
----------

Latest condition (for 100m inlet) covers the whole time range.

<img width="600" height="300" alt="rank_stack_scenario1" src="https://github.com/user-attachments/assets/fb29b04e-a479-483b-9596-11cc844e1973" />

```
def test_rank_top_layer():
    """
    Scenario 1: Test combine_rank for case where the latest condition (for 100m inlet) covers the whole time range.
    Expect: 1 condition. 100m covers 2012-01-01 - 2013-01-01
    """
    # Top layer (100m) covers whole time range - expect 100m for all
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    assert output == expected_output

    # plot_rank_stack(start, end, ranks, title="Scenario 1", include_combined=True, save_fig=True, output_name="rank_stack_scenario1.png")
    print("Scenario 1")
    print("Expect: 1 condition. 100m covers 2012-01-01 - 2013-01-01")
    for row in output:
        print(row)
```

e.g. input to `combine_rank` function would be something like

```
    start = Timestamp("2012-01-01")  # Start of whole date range
    end = Timestamp("2014-01-01")  # End of whole date range
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
            {"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}] # defined conditions

    output = combine_rank(start, end, ranks)
```

Scenario 2 
----------

End date extends beyond the ranks which have been set (otherwise same as Scenario 1).

<img width="600" height="300" alt="rank_stack_scenario2" src="https://github.com/user-attachments/assets/8e711d2b-a817-4aed-b220-334e89dceea2" />

```
def test_rank_range_extend():
    """
    Scenario 2: Test combine_rank for case where the end date extends beyond the ranks which have been set
        (otherwise same as Scenario 1).
    Expect: 2 conditions. 100m covers 2012-01-01 - 2013-01-01, None beyond this
    """
    # End extends beyond ranks - expect None for end
    start = Timestamp("2012-01-01")
    end = Timestamp("2014-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
            {"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2013-01-01"), "end":Timestamp("2014-01-01"), "keys":None}]

    assert output == expected_output

    # plot_rank_stack(start, end, ranks, title="Scenario 2", include_combined=True, save_fig=True, output_name="rank_stack_scenario2.png")
    print("Scenario 2")
    print("Expect: 2 conditions. 100m covers 2012-01-01 - 2013-01-01, None beyond this")
    for row in output:
        print(row)
```


Scenario 3
----------

Case with 2 conditions (2 different inlets). The earliest (for 10m inlet) covers the whole time range and the latest (for 100m inlet) only covers some of the time range (second half).

<img width="600" height="300" alt="rank_stack_scenario3" src="https://github.com/user-attachments/assets/c0b7433e-43c7-4091-93ab-45e2dbf99398" />

```
def test_rank_limited_overlap():
    """
    Scenario 3: Test combine_rank for case with 2 conditions (2 different inlets).
        The earliest (for 10m inlet) covers the whole time range and the latest (for 100m inlet)
        only covers some of the time range (second half).
    Expect: 2 conditions. 10m 2012-01-01 - 2012-06-01, 100m 2016-01-01 - 2013-01-01
    """
    # Top layer only for second half of time range
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    assert output == expected_output

    # plot_rank_stack(start, end, ranks, title="Scenario 3", include_combined=True, save_fig=True, output_name="rank_stack_scenario3.png")
    print("Scenario 3")
    print("Expect: 2 conditions. 10m 2012-01-01 - 2012-06-01, 100m 2016-01-01 - 2013-01-01")
    for row in output:
        print(row)
```

Scenario 4
----------

Case with 3 conditions (3 inlets) which overlap.

<img width="600" height="300" alt="rank_stack_scenario4" src="https://github.com/user-attachments/assets/cd2e60d6-82f0-492f-ac7f-f85218f633eb" />

```
def test_rank_three_conditions():
    """
    Scenario 4: Test combine_rank for case with 3 conditions (3 inlets) which overlap.
    Expect: 3 conditions. 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01 - 2013-01-01
    """
    # Three layers
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
             {"start":Timestamp("2012-09-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-09-01"), "keys":{"inlet":"50m"}},
                       {"start":Timestamp("2012-09-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"100m"}}]

    assert output == expected_output

    # plot_rank_stack(start, end, ranks, title="Scenario 4", include_combined=True, save_fig=True, output_name="rank_stack_scenario4.png")
    print("Scenario 4")
    print("Expect: 3 conditions. 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01 - 2013-01-01")
    for row in output:
        print(row)
```

Scenario 5
----------

Case with 3 conditions (3 inlets). Same setup as Scenario 4 but latest condition does not extent to the end date.

<img width="600" height="300" alt="rank_stack_scenario5" src="https://github.com/user-attachments/assets/ce3c74ea-c922-4093-8d9d-84b65dac8638" />

```
def test_rank_short_top_layer():
    """
    Scenario 5: Test combine_rank for case with 3 conditions (3 inlets).
        Same setup as Scenario 4 but latest condition does not extent to the end date.
    Expect: 4 conditions. 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01, 50m 2012-12-01 - 2013-01-01
    """
    # Bottom layer end date superceded by layer above start date
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
             {"start":Timestamp("2012-09-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-09-01"), "keys":{"inlet":"50m"}},
                       {"start":Timestamp("2012-09-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-12-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}}]

    assert output == expected_output

    # 10m  - from 2012-01-01 - 2012-06-01
    # 50m  - from 2012-06-01 - 2012-09-01
    # 100m - from 2012-09-01 - 2012-12-01
    # 50m  - from 2012-12-01 - 2013-01-01

    # plot_rank_stack(start, end, ranks, title="Scenario 5", include_combined=True, save_fig=True, output_name="rank_stack_scenario5.png")
    print("Scenario 5")
    print("Expect: 4 conditions. 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01, 50m 2012-12-01 - 2013-01-01")
    for row in output:
        print(row)
```


Scenario 6
----------

Case with 3 conditions (3 inlets) with extended start and end dates for whole range. Same setup as Scenario 5 but with start and end dates extended beyond ranked data.

<img width="600" height="300" alt="rank_stack_scenario6" src="https://github.com/user-attachments/assets/3a1df863-b9fd-45f1-8966-601d44ce42db" />

```
def test_rank_range_extend_2():
    """
    Scenario 6: Test combine_rank for case with 3 conditions (3 inlets) with extended start and end dates for whole range.
        Same setup as Scenario 5 but with start and end dates extended beyond ranked data.
    Expect: 6 conditions. None, 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01, 50m 2012-12-01 - 2013-01-01, None
    """

    # Same as Scenario 5 with start and end extended (expect None)
    start = Timestamp("2011-01-01")
    end = Timestamp("2014-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
             {"start":Timestamp("2012-09-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2011-01-01"), "end":Timestamp("2012-01-01"), "keys":None},
                       {"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-09-01"), "keys":{"inlet":"50m"}},
                       {"start":Timestamp("2012-09-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-12-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
                       {"start":Timestamp("2013-01-01"), "end":Timestamp("2014-01-01"), "keys":None}]

    assert output == expected_output

    # None - from 2011-01-01 - 2012-01-01
    # 10m  - from 2012-01-01 - 2012-06-01
    # 50m  - from 2012-06-01 - 2012-09-01
    # 100m - from 2012-09-01 - 2012-12-01
    # 50m  - from 2012-12-01 - 2013-01-01
    # None - from 2013-01-01 - 2014-01-01

    # plot_rank_stack(start, end, ranks, title="Scenario 6", include_combined=True, save_fig=True, output_name="rank_stack_scenario6.png")
    print("Scenario 6")
    print("Expect: 6 conditions. None, 10m 2012-01-01, 50m 2012-06-01, 100m 2012-09-01, 50m 2012-12-01 - 2013-01-01, None")
    for row in output:
        print(row)
```

Scenario 7
----------

Case with 3 conditions (3 inlets). Top condition (for 100m) overlaps and is earlier than condition below (for 50m).

<img width="600" height="300" alt="rank_stack_scenario7" src="https://github.com/user-attachments/assets/09d2a31a-3775-4770-9ced-28984ac05257" />

```
def test_rank_three_layer_2():
    """
    Scenario 7: Test combine_rank for case with 3 conditions (3 inlets).
        Top condition (for 100m) overlaps and is earlier than condition below (for 50m).
    Expect: 3 conditions. 10m 2012-01-01, 100m 2012-06-01, 50m 2012-12-01 - 2013-01-01
    """
    # Bottom layer end date superceded by *top layer* start date
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-09-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-12-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}}]

    assert output == expected_output

    # 10m  - from 2012-01-01 - 2012-06-01
    # 100m - from 2012-06-01 - 2012-12-01
    # 50m  - from 2012-12-01 - 2013-01-01

    # plot_rank_stack(start, end, ranks, title="Scenario 7", include_combined=True, save_fig=True, output_name="rank_stack_scenario7.png")
    print("Scenario 7")
    print("Expect: 3 conditions. 10m 2012-01-01, 100m 2012-06-01, 50m 2012-12-01 - 2013-01-01")
    for row in output:
        print(row)
```

Scenario 8
----------

Case where multiple conditions are applicable to the same inlet. 4 conditions (3 inlets).

<img width="600" height="300" alt="rank_stack_scenario8" src="https://github.com/user-attachments/assets/2cc6e6e2-be16-4d2d-8226-fb4c2a77daa1" />

```
def test_rank_repeat_inlet():
    """
    Scenario 8: Test combine_rank for case where multiple conditions are applicable to the same inlet.
        4 conditions (3 inlets).
    Expect: 5 conditions. 10m 2012-01-01, 100m 2012-06-01, 10m 2012-07-01, 100m 2012-08-01, 50m 2012-12-01 - 2013-01-01
    """
    # Scenario 8 - 10m layer repeated twice (bottom and top)
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"10m"}},
             {"start":Timestamp("2012-09-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}},
             {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
             {"start":Timestamp("2012-07-01"), "end":Timestamp("2012-08-01"), "keys":{"inlet":"10m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-06-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-07-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-07-01"), "end":Timestamp("2012-08-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-08-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-12-01"), "end":Timestamp("2013-01-01"), "keys":{"inlet":"50m"}}]

    assert output == expected_output

    # 10m  - from 2012-01-01 - 2012-06-01
    # 100m - from 2012-06-01 - 2012-07-01
    # 10m  - from 2012-07-01 - 2012-08-01
    # 100m - from 2012-08-01 - 2012-12-01
    # 50m  - from 2012-12-01 - 2013-01-01

    # plot_rank_stack(start, end, ranks, title="Scenario 8", include_combined=True, save_fig=True, output_name="rank_stack_scenario8.png")
    print("Scenario 8")
    print("Expect: 5 conditions. 10m 2012-01-01, 100m 2012-06-01, 10m 2012-07-01, 100m 2012-08-01, 50m 2012-12-01 - 2013-01-01")
    for row in output:
        print(row)
```

Scenario 9
----------

Case where there are gaps in the ranking (2 conditions).

<img width="600" height="300" alt="rank_stack_scenario9" src="https://github.com/user-attachments/assets/7d107727-e500-4bbe-89c0-73fa894c38e0" />

```
def test_rank_with_gaps():
    """
    Scenario 9: Test combine_rank for case where there are gaps in the ranking (2 conditions).
    Expect: Expect: 4 conditions. 10m 2012-01-01, None 2012-05-01, 100m 2012-06-01, None 2012-12-01 - 2013-01-01
    """
    # Scenario 9 - gap within timestamps
    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-05-01"), "keys":{"inlet":"10m"}},
            {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}}]

    output = combine_rank(start, end, ranks)

    expected_output = [{"start":Timestamp("2012-01-01"), "end":Timestamp("2012-05-01"), "keys":{"inlet":"10m"}},
                       {"start":Timestamp("2012-05-01"), "end":Timestamp("2012-06-01"), "keys":None},
                       {"start":Timestamp("2012-06-01"), "end":Timestamp("2012-12-01"), "keys":{"inlet":"100m"}},
                       {"start":Timestamp("2012-12-01"), "end":Timestamp("2013-01-01"), "keys":None}]

    assert output == expected_output

    # 10m  - from 2012-01-01 - 2012-05-01
    # None - from 2012-05-01 - 2012-06-01
    # 100m - from 2012-06-01 - 2012-12-01
    # None - from 2012-12-01 - 2013-01-01

    # plot_rank_stack(start, end, ranks, title="Scenario 9", include_combined=True, save_fig=True, output_name="rank_stack_scenario9.png")
    print("Scenario 9")
    print("Expect: 4 conditions. 10m 2012-01-01, None 2012-05-01, 100m 2012-06-01, None 2012-12-01 - 2013-01-01")
    for row in output:
        print(row)
```

Example csv input file to set ranks
===================================

Examples of csv file which contains the ranking rules. This could either be created by specifying the details manually (through `add_rank`) or potentially defined and read in to determine the ranks on the fly.

Example related to Scenario 1
-----------------------------
Simple example csv file::

    site,inlet,rank_on,start_date,end_date
    tac,100m,inlet,2012-01-01,2013-01-01
    tac,10m,inlet,2012-01-01,2012-06-01

Example::

    view_data_ranks()
    
    site    species    inlet    rank_on	start_date    end_date
    tac     NaN        100m     inlet   2012-01-01    2013-01-01
    tac     NaN        10m      inlet   2012-01-01    2012-06-01

    -->

    start = Timestamp("2012-01-01")
    end = Timestamp("2013-01-01")
    ranks = [
             {"start": "2010-01-01", "end": "2015-01-01", "keys": {"inlet": "100m"}},
             {"start": "2012-01-01", "end": "2013-01-01", "keys": {"inlet": "10m"}},
            ]

More general example
--------------------

[example_ranking_file.csv](https://github.com/user-attachments/files/22678479/example_ranking_file.csv)

```
# blank = ""all"" (or *)"
site,species,inlet,instrument,network,rank_on,start_date,end_date
hfd,,100m,,,inlet,,
tac,,100m,,,inlet,,
mhd,,,,AGAGE,network,,
bsd,,100m,GCMS,,instrument,,
tac,co2,10m,,,inlet,01/01/2012,01/01/2013
bsd,,100m,GCMD,,instrument,31/07/2021,01/03/2022
bsd,,10m,,,inlet,03/02/2018,08/04/2019
```

How do we turn this input / storage into the appropriate `ranks` input for the `combine_ranks` function? Seems like the "rank_on" ("different" in org tutorial docs) value needs to be used to create the appropriate set of conditions for this? For the definitions can have the rule that the only keyword which can be different is the `rank_on` (alt. name `different`) keyword - all others must be the same or blank.

Example::

    view_data_ranks(site="tac")
    
    site    species    inlet    rank_on	start_date    end_date
    tac     NaN        100m     inlet   NaN           NaN   
    tac     co2        10m      inlet   2012-01-01    2013-01-01

    -->

    start = Timestamp("2010-01-01")
    end = Timestamp("2015-01-01")
    ranks = [
             {"start": "2010-01-01", "end": "2015-01-01", "keys": {"inlet": "100m"}},
             {"start": "2012-01-01", "end": "2013-01-01", "keys": {"inlet": "10m", "species": "co2"}},
            ]