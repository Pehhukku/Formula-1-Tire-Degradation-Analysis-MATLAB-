clear; 
clc; 
close all;

%% Loading Data
fprintf('Loading Kaggle F1 datasets...\n');

try
    lap_times = readtable('lap_times.csv');
    races = readtable('races.csv');
    results = readtable('results.csv');
    drivers = readtable('drivers.csv');
catch
    error('Make sure all CSV files (lap_times.csv, races.csv, results.csv, drivers.csv) are in the current folder.');
end

fprintf('Data loaded successfully!\n');

%% Display Available Years
available_years = unique(races.year);
fprintf('\nAvailable years: ');
fprintf('%d ', available_years);
fprintf('\n');

%% Year
while true
    user_year = input('\nEnter year to analyze (e.g., 2023): ');
    if ismember(user_year, available_years)
        target_year = user_year;
        break;
    else
        fprintf('Year %d not available. Available years: ', user_year);
        fprintf('%d ', available_years);
        fprintf('\n');
    end
end

%% Display Available Races for Selected Year
year_races = races(races.year == target_year, :);
fprintf('\nAvailable races in %d:\n', target_year);
for i = 1:height(year_races)
    if iscell(year_races.name)
        race_name = year_races.name{i};
    else
        race_name = string(year_races.name(i));
    end
    fprintf('%2d. %s (Round %d)\n', i, race_name, year_races.round(i));
end

%% Race Selection
while true
    race_choice = input(sprintf('\nSelect race number (1-%d): ', height(year_races)));
    if race_choice >= 1 && race_choice <= height(year_races)
        race_idx = race_choice;
        break;
    else
        fprintf('Please enter a number between 1 and %d.\n', height(year_races));
    end
end

% Get selected race details
selected_race = year_races(race_idx, :);
race_id = selected_race.raceId;

if iscell(selected_race.name)
    race_name = selected_race.name{1};
else
    race_name = string(selected_race.name);
end

fprintf('\nSelected race: %s %d (raceId: %d)\n', race_name, target_year, race_id);

%% Get Lap Times for Selected Race
race_laps = lap_times(lap_times.raceId == race_id, :);
fprintf('Total lap data points for this race: %d\n', height(race_laps));

% Convert milliseconds to seconds
if ismember('milliseconds', race_laps.Properties.VariableNames)
    race_laps.LapTimeSeconds = race_laps.milliseconds / 1000;
    fprintf('Using milliseconds column for lap times.\n');
elseif ismember('time', race_laps.Properties.VariableNames)
    race_laps.LapTimeSeconds = convertTimeToSeconds(race_laps.time);
    fprintf('Using time column for lap times.\n');
else
    error('No time data found in lap_times.csv');
end

%% Display Available Drivers for Selected Race
race_laps_with_names = innerjoin(race_laps, drivers(:, {'driverId', 'driverRef', 'forename', 'surname'}), 'Keys', 'driverId');

race_laps_with_names.DisplayName = cell(height(race_laps_with_names), 1);
for i = 1:height(race_laps_with_names)
    if iscell(race_laps_with_names.forename) && iscell(race_laps_with_names.surname)
        race_laps_with_names.DisplayName{i} = sprintf('%s %s (%s)', ...
            race_laps_with_names.forename{i}, ...
            race_laps_with_names.surname{i}, ...
            race_laps_with_names.driverRef{i});
    else
        race_laps_with_names.DisplayName{i} = sprintf('Driver %d', race_laps_with_names.driverId(i));
    end
end

% Get unique drivers
[unique_drivers, unique_indices] = unique(race_laps_with_names.driverId);
fprintf('\nAvailable drivers in this race:\n');

driver_info = cell(length(unique_drivers), 3);
for i = 1:length(unique_drivers)
    idx = unique_indices(i);
    driver_id = unique_drivers(i);
    
    % Count laps for this driver
    lap_count = sum(race_laps_with_names.driverId == driver_id);
    
    % Get driver info
    if iscell(race_laps_with_names.DisplayName)
        driver_name = race_laps_with_names.DisplayName{idx};
    else
        driver_name = string(race_laps_with_names.DisplayName(idx));
    end
    
    fprintf('%2d. %s (%d laps)\n', i, driver_name, lap_count);
    driver_info{i, 1} = driver_id;
    driver_info{i, 2} = driver_name;
    driver_info{i, 3} = lap_count;
end

%% Driver Selection
while true
    driver_choice = input(sprintf('\nSelect driver number (1-%d): ', length(unique_drivers)));
    if driver_choice >= 1 && driver_choice <= length(unique_drivers)
        selected_driver_id = driver_info{driver_choice, 1};
        selected_driver_name = driver_info{driver_choice, 2};
        selected_lap_count = driver_info{driver_choice, 3};
        break;
    else
        fprintf('Please enter a number between 1 and %d.\n', length(unique_drivers));
    end
end

fprintf('\nSelected driver: %s (%d laps)\n', selected_driver_name, selected_lap_count);

%% Filter Data for Selected Driver
driver_laps = race_laps_with_names(race_laps_with_names.driverId == selected_driver_id, :);

driver_laps = sortrows(driver_laps, 'lap');

%% Stint Strategy
fprintf('\n=== STINT CONFIGURATION ===\n');
fprintf('Total laps for %s: %d\n', selected_driver_name, height(driver_laps));
min_lap = min(driver_laps.lap);
max_lap = max(driver_laps.lap);
fprintf('Lap range: %d to %d\n', min_lap, max_lap);

while true
    fprintf('\nSelect stint configuration:\n');
    fprintf('1. Auto (split into equal stints)\n');
    fprintf('2. Manual - Specify stint ranges (F1 realistic)\n');
    fprintf('3. Single stint (no pit stops)\n');
    fprintf('4. Use actual pit stop data (if available)\n');
    
    stint_choice = input('Enter choice (1-4): ');
    
    if stint_choice == 1
        fprintf('\nAuto stint configuration\n');
        fprintf('Total laps: %d\n', height(driver_laps));
        
        while true
            num_stints = input('How many stints? (2-5): ');
            if num_stints >= 2 && num_stints <= 5
                break;
            else
                fprintf('Please enter 2-5\n');
            end
        end
        
        total_laps = height(driver_laps);
        laps_per_stint = floor(total_laps / num_stints);
        remainder = mod(total_laps, num_stints);
        
        stints = [];
        current_lap = 1;
        for stint_num = 1:num_stints
            stint_laps = laps_per_stint;
            if stint_num <= remainder
                stint_laps = stint_laps + 1;
            end
            
            stints = [stints; stint_num * ones(stint_laps, 1)];
            fprintf('Stint %d: laps %d-%d (%d laps)\n', ...
                stint_num, current_lap, current_lap + stint_laps - 1, stint_laps);
            current_lap = current_lap + stint_laps;
        end
        
        driver_laps.Stint = stints;
        fprintf('Auto configuration: %d stints created\n', num_stints);
        break;
        
    elseif stint_choice == 2
        fprintf('\n=== MANUAL STINT CONFIGURATION ===\n');
        fprintf('Example: Max Verstappen 2023 Spanish GP\n');
        fprintf('  Stint 1: laps 1-18 (Soft)\n');
        fprintf('  Stint 2: laps 19-40 (Medium)\n');
        fprintf('  Stint 3: laps 41-66 (Medium)\n');
        fprintf('\nTotal laps available: %d (lap %d to %d)\n', ...
            height(driver_laps), min_lap, max_lap);
        
        stints = zeros(height(driver_laps), 1);
        stint_count = 0;
        continue_configuring = true;
        
        while continue_configuring
            stint_count = stint_count + 1;
            if stint_count == 1
                start_lap = min_lap;
                fprintf('\nStint %d starts at lap %d\n', stint_count, start_lap);
            else
                while true
                    start_lap = input(sprintf('Enter START lap for stint %d: ', stint_count));
                    if start_lap >= min_lap && start_lap <= max_lap
                        if stint_count > 1
                            prev_end = find(driver_laps.lap == start_lap - 1, 1);
                            if isempty(prev_end)
                                fprintf('Start lap must be after previous stint end.\n');
                                continue;
                            end
                        end
                        break;
                    else
                        fprintf('Lap must be between %d and %d.\n', min_lap, max_lap);
                    end
                end
            end
            while true
                if stint_count == 1 && height(driver_laps) > 1
                    fprintf('Available end laps: %d to %d\n', start_lap + 1, max_lap);
                end
                
                end_lap = input(sprintf('Enter END lap for stint %d (0 if this is the final stint): ', stint_count));
                
                if end_lap == 0
                    end_lap = max_lap;
                    continue_configuring = false;
                    fprintf('Final stint: laps %d-%d\n', start_lap, end_lap);
                    break;
                elseif end_lap > start_lap && end_lap <= max_lap
                    fprintf('Stint %d: laps %d-%d\n', stint_count, start_lap, end_lap);
                    break;
                else
                    fprintf('End lap must be > start lap and <= %d\n', max_lap);
                end
            end
            
            stint_indices = driver_laps.lap >= start_lap & driver_laps.lap <= end_lap;
            driver_laps.Stint(stint_indices) = stint_count;
            
            stint_lap_count = sum(stint_indices);
            fprintf('  -> %d laps in stint %d\n', stint_lap_count, stint_count);
            
            assigned_laps = sum(driver_laps.Stint > 0);
            remaining_laps = height(driver_laps) - assigned_laps;
            
            if remaining_laps == 0
                fprintf('All laps assigned!\n');
                continue_configuring = false;
            elseif remaining_laps > 0 && end_lap < max_lap
                fprintf('%d laps remaining (lap %d to %d)\n', ...
                    remaining_laps, end_lap + 1, max_lap);
                
                if stint_count >= 5
                    fprintf('Maximum 5 stints reached. Making remaining laps final stint.\n');
                    remaining_indices = driver_laps.Stint == 0;
                    driver_laps.Stint(remaining_indices) = stint_count + 1;
                    fprintf('Assigned remaining laps to stint %d\n', stint_count + 1);
                    continue_configuring = false;
                else
                    cont = input('Configure another stint? (y/n): ', 's');
                    if ~strcmpi(cont, 'y')
                        remaining_indices = driver_laps.Stint == 0;
                        driver_laps.Stint(remaining_indices) = stint_count + 1;
                        fprintf('Assigned remaining laps to stint %d\n', stint_count + 1);
                        continue_configuring = false;
                    end
                end
            end
        end
        
        fprintf('Manual configuration complete: %d stints created\n', max(driver_laps.Stint));
        break;
        
    elseif stint_choice == 3
        driver_laps.Stint = ones(height(driver_laps), 1);
        fprintf('Single stint configuration selected.\n');
        break;
        
    elseif stint_choice == 4
        try
            fprintf('\nAttempting to load pit stop data...\n');
            pit_stops = readtable('pit_stops.csv');
            driver_pits = pit_stops(pit_stops.raceId == race_id & ...
                                   pit_stops.driverId == selected_driver_id, :);
            
            if ~isempty(driver_pits)
                fprintf('Found %d pit stops for %s\n', height(driver_pits), selected_driver_name);
                fprintf('Pit stop laps: ');
                fprintf('%d ', sort(driver_pits.lap));
                fprintf('\n');
                
                pit_laps = sort(driver_pits.lap);
                stints = ones(height(driver_laps), 1);
                current_stint = 1;
                
                for lap_idx = 1:height(driver_laps)
                    current_lap = driver_laps.lap(lap_idx);
                    if ismember(current_lap, pit_laps)
                        current_stint = current_stint + 1;
                    end
                    stints(lap_idx) = current_stint;
                end
                
                driver_laps.Stint = stints;
                fprintf('Using actual pit stop data: %d stints created\n', max(stints));
            else
                fprintf('No pit stop data found for this driver. Using manual configuration instead.\n');
                stint_choice = 2;
                continue;  
            end
        catch
            fprintf('Could not load pit_stops.csv. Using manual configuration instead.\n');
            stint_choice = 2;
            continue;  
        end
        break;
        
    else
        fprintf('Invalid choice. Please enter 1, 2, 3, or 4.\n');
    end
end

%% Display Stint Summary
fprintf('\n=== STINT SUMMARY ===\n');
unique_stints = unique(driver_laps.Stint);
for i = 1:length(unique_stints)
    stint_num = unique_stints(i);
    stint_indices = driver_laps.Stint == stint_num;
    stint_laps = driver_laps.lap(stint_indices);
    stint_start = min(stint_laps);
    stint_end = max(stint_laps);
    stint_count = sum(stint_indices);
    
    fprintf('Stint %d: laps %d-%d (%d laps)\n', ...
        stint_num, stint_start, stint_end, stint_count);
end

%% Calculate TyreLife and Assign Compounds
driver_laps.TyreLife = zeros(height(driver_laps), 1);
unique_stints = unique(driver_laps.Stint);

for i = 1:length(unique_stints)
    stint_num = unique_stints(i);
    stint_indices = driver_laps.Stint == stint_num;
    driver_laps.TyreLife(stint_indices) = 1:sum(stint_indices);
end

%% Assign tire compounds
fprintf('\n=== TIRE COMPOUND ASSIGNMENT ===\n');
fprintf('Typical F1 compound strategies:\n');
fprintf('1. SOFT - Fastest but shortest life (10-25 laps)\n');
fprintf('2. MEDIUM - Balanced (20-40 laps)\n');
fprintf('3. HARD - Slowest but longest life (30-50+ laps)\n');
fprintf('4. INTERMEDIATE - Wet track with standing water\n');
fprintf('5. WET - Heavy rain conditions\n');

compound_options = {'SOFT', 'MEDIUM', 'HARD', 'INTERMEDIATE', 'WET'};
driver_laps.Compound = cell(height(driver_laps), 1);
unique_stints = unique(driver_laps.Stint);

for i = 1:length(unique_stints)
    stint_num = unique_stints(i);
    stint_indices = driver_laps.Stint == stint_num;
    stint_laps = driver_laps.lap(stint_indices);
    stint_length = length(stint_laps);
    
    fprintf('\nStint %d (laps %d-%d, %d laps):\n', ...
        stint_num, min(stint_laps), max(stint_laps), stint_length);
    
    if stint_length <= 15
        suggestion = 'SOFT (short stint)';
    elseif stint_length <= 25
        suggestion = 'SOFT or MEDIUM';
    elseif stint_length <= 35
        suggestion = 'MEDIUM (typical race stint)';
    elseif stint_length <= 45
        suggestion = 'MEDIUM or HARD';
    else
        suggestion = 'HARD (long stint)';
    end
    
    fprintf('Suggestion: %s\n', suggestion);
    fprintf('Available compounds: ');
    for j = 1:length(compound_options)
        fprintf('%d. %s ', j, compound_options{j});
    end
    fprintf('\n');
    
    while true
        compound_choice = input(sprintf('Select compound for stint %d (1-%d): ', ...
            stint_num, length(compound_options)));
        
        if compound_choice >= 1 && compound_choice <= length(compound_options)
            selected_compound = compound_options{compound_choice};
            driver_laps.Compound(stint_indices) = {selected_compound};
            
            if strcmp(selected_compound, 'SOFT') && stint_length > 25
                fprintf('Warning: SOFT tires typically last 10-25 laps. This stint is %d laps.\n', stint_length);
                confirm = input('Continue anyway? (y/n): ', 's');
                if ~strcmpi(confirm, 'y')
                    continue;
                end
            elseif strcmp(selected_compound, 'INTERMEDIATE') || strcmp(selected_compound, 'WET')
                fprintf('Note: %s tires are for wet conditions.\n', selected_compound);
            end
            
            fprintf('Assigned %s compound to stint %d\n', selected_compound, stint_num);
            break;
        else
            fprintf('Please enter a number between 1 and %d.\n', length(compound_options));
        end
    end
end

%% Display final tire strategy
fprintf('\n=== FINAL TIRE STRATEGY ===\n');
for i = 1:length(unique_stints)
    stint_num = unique_stints(i);
    stint_indices = driver_laps.Stint == stint_num;
    stint_laps = driver_laps.lap(stint_indices);
    compound = driver_laps.Compound{find(stint_indices, 1)};
    
    fprintf('Stint %d: laps %d-%d, %s (%d laps)\n', ...
        stint_num, min(stint_laps), max(stint_laps), compound, length(stint_laps));
end

%% Data Cleaning
fprintf('\n=== DATA CLEANING ===\n');
total_laps = height(driver_laps);

if total_laps > 3
    lap_times = driver_laps.LapTimeSeconds;
    Q1 = quantile(lap_times, 0.25);
    Q3 = quantile(lap_times, 0.75);
    IQR = Q3 - Q1;
    lower_bound = Q1 - 1.5 * IQR;
    upper_bound = Q3 + 1.5 * IQR;
    
    clean_indices = lap_times >= lower_bound & lap_times <= upper_bound;
    cleaned_data = driver_laps(clean_indices, :);
    
    removed_count = sum(~clean_indices);
    fprintf('Removed %d outlier lap(s)\n', removed_count);
    
    if removed_count > 0
        fprintf('Removed lap numbers: ');
        removed_laps = driver_laps.lap(~clean_indices);
        fprintf('%d ', removed_laps);
        fprintf('\n');
    end
else
    cleaned_data = driver_laps;
end

fprintf('Final dataset: %d laps\n', height(cleaned_data));

%% Save Cleaned Data
output_filename = sprintf('f1_analysis_%s_%d_%s.csv', ...
    strrep(race_name, ' ', '_'), target_year, strrep(selected_driver_name, ' ', '_'));
writetable(cleaned_data, output_filename);
fprintf('Cleaned data saved to: %s\n', output_filename);

%% Analysis Type
fprintf('\n=== ANALYSIS OPTIONS ===\n');
fprintf('Select analysis type:\n');
fprintf('1. Quick Analysis (basic plots and stats)\n');
fprintf('2. Full Numerical Analysis (polynomial fitting, splines, error analysis)\n');
fprintf('3. Both\n');

while true
    analysis_choice = input('Enter choice (1-3): ');
    if analysis_choice >= 1 && analysis_choice <= 3
        break;
    else
        fprintf('Please enter 1, 2, or 3.\n');
    end
end

%% Run Selected Analysis
if analysis_choice == 1 || analysis_choice == 3
    run_quick_analysis(cleaned_data, selected_driver_name, race_name, target_year);
end

if analysis_choice == 2 || analysis_choice == 3
    run_full_numerical_analysis(cleaned_data, selected_driver_name, race_name, target_year);
end

fprintf('\n=== ANALYSIS COMPLETE ===\n');
fprintf('Results saved in:\n');
fprintf('  - Data file: %s\n', output_filename);
fprintf('  - MATLAB figures (can be saved using File > Save As)\n');

%% Helper Functions
function seconds = convertTimeToSeconds(time_cell)
    seconds = zeros(length(time_cell), 1);
    for i = 1:length(time_cell)
        time_str = time_cell{i};
        if contains(time_str, ':')
            parts = strsplit(time_str, ':');
            if length(parts) == 2
                seconds(i) = str2double(parts{1}) * 60 + str2double(parts{2});
            else
                seconds(i) = str2double(time_str);
            end
        else
            seconds(i) = str2double(time_str);
        end
    end
end

function run_quick_analysis(data, driver_name, race_name, year)
    figure('Position', [100, 100, 1200, 800], 'Name', 'Quick Analysis');
    
    % 1. Lap times by lap number
    subplot(2, 3, 1);
    plot(data.lap, data.LapTimeSeconds, 'bo-', 'MarkerSize', 4, 'LineWidth', 1);
    xlabel('Lap Number');
    ylabel('Lap Time (seconds)');
    title(sprintf('%s\n%s %d', driver_name, race_name, year));
    grid on;
    
    % 2. Lap times by stint
    subplot(2, 3, 2);
    unique_stints = unique(data.Stint);
    colors = ['r', 'g', 'b', 'm', 'c'];
    for i = 1:length(unique_stints)
        stint_num = unique_stints(i);
        stint_data = data(data.Stint == stint_num, :);
        if iscell(stint_data.Compound)
            compound = stint_data.Compound{1};
        else
            compound = stint_data.Compound(1);
        end
        plot(stint_data.lap, stint_data.LapTimeSeconds, 'o-', ...
             'Color', colors(mod(i-1, length(colors))+1), ...
             'MarkerSize', 4, 'LineWidth', 2, ...
             'DisplayName', sprintf('Stint %d (%s)', stint_num, compound));
        grid on;
        hold on;
    end
    function run_quick_analysis(data, driver_name, race_name, year)
    figure('Position', [100, 100, 1200, 800], 'Name', 'Quick Analysis');
    
    % 1. Lap times by lap number
    subplot(2, 3, 1);
    plot(data.lap, data.LapTimeSeconds, 'bo-', 'MarkerSize', 4, 'LineWidth', 1);
    xlabel('Lap Number');
    ylabel('Lap Time (seconds)');
    title(sprintf('%s\n%s %d', driver_name, race_name, year));
    grid on;
    
    % 2. Lap times by stint
    subplot(2, 3, 2);
    unique_stints = unique(data.Stint);
    colors = ['r', 'g', 'b', 'm', 'c'];
    for i = 1:length(unique_stints)
        stint_num = unique_stints(i);
        stint_data = data(data.Stint == stint_num, :);
        if iscell(stint_data.Compound)
            compound = stint_data.Compound{1};
        else
            compound = stint_data.Compound(1);
        end
        plot(stint_data.lap, stint_data.LapTimeSeconds, 'o-', ...
             'Color', colors(mod(i-1, length(colors))+1), ...
             'MarkerSize', 4, 'LineWidth', 2, ...
             'DisplayName', sprintf('Stint %d (%s)', stint_num, compound));
        grid on;
        hold on;
    end
    xlabel('Lap Number');
    ylabel('Lap Time (seconds)');
    title('Lap Times by Stint');
    legend('Location', 'best');
    grid on;
    
    % 3. Tire degradation
    subplot(2, 3, 3);
    for i = 1:length(unique_stints)
        stint_num = unique_stints(i);
        stint_data = data(data.Stint == stint_num, :);
        if iscell(stint_data.Compound)
            compound = stint_data.Compound{1};
        else
            compound = stint_data.Compound(1);
        end
        plot(stint_data.TyreLife, stint_data.LapTimeSeconds, 'o-', ...
             'Color', colors(mod(i-1, length(colors))+1), ...
             'MarkerSize', 5, 'LineWidth', 2, ...
             'DisplayName', sprintf('Stint %d (%s)', stint_num, compound));
        grid on;
        hold on;
    end
    xlabel('Tyre Life (laps into stint)');
    ylabel('Lap Time (seconds)');
    title('Tire Degradation Analysis');
    legend('Location', 'best');
    grid on;
    
    % 4. Lap time distribution
    subplot(2, 3, 4);
    histogram(data.LapTimeSeconds, 10, 'FaceColor', 'blue', 'EdgeColor', 'black');
    xlabel('Lap Time (seconds)');
    ylabel('Frequency');
    title('Lap Time Distribution');
    grid on;
    
    % 5. Basic statistics
    subplot(2, 3, 5);
    stats_labels = {'Mean', 'Std Dev', 'Min', 'Max', 'Range'};
    stats_values = [mean(data.LapTimeSeconds), std(data.LapTimeSeconds), ...
                    min(data.LapTimeSeconds), max(data.LapTimeSeconds), ...
                    max(data.LapTimeSeconds)-min(data.LapTimeSeconds)];
    bar(stats_values);
    set(gca, 'XTickLabel', stats_labels);
    ylabel('Lap Time (seconds)');
    title('Basic Statistics');
    grid on;
    
    % 6. Stint summary - FIXED VERSION
    subplot(2, 3, 6);
    stint_summary = zeros(length(unique_stints), 3);
    for i = 1:length(unique_stints)
        stint_num = unique_stints(i);
        stint_data = data(data.Stint == stint_num, :);
        stint_summary(i, 1) = stint_num;
        stint_summary(i, 2) = mean(stint_data.LapTimeSeconds);
        stint_summary(i, 3) = max(stint_data.LapTimeSeconds) - min(stint_data.LapTimeSeconds);
    end
    bar(stint_summary(:, 2));
    
    x_tick_labels = cell(length(unique_stints), 1);
    for i = 1:length(unique_stints)
        x_tick_labels{i} = sprintf('Stint %d', unique_stints(i));
    end
    set(gca, 'XTick', 1:length(unique_stints), 'XTickLabel', x_tick_labels);
    
    ylabel('Average Lap Time (seconds)');
    title('Stint Performance');
    grid on;
end
end

function run_full_numerical_analysis(data, driver_name, race_name, year)
    fprintf('\nRunning full numerical analysis...\n');
    lap_time = data.LapTimeSeconds;
    tyre_life = data.TyreLife;
    stint = data.Stint;
    unique_stints = unique(stint);
    
    for i = 1:length(unique_stints)
        target_stint = unique_stints(i);
        stint_indices = stint == target_stint;
        if sum(stint_indices) < 4
            fprintf('Skipping stint %d - insufficient data (%d points, need at least 4)\n', target_stint, sum(stint_indices));
            continue;
        end
        
        stint_data = data(stint_indices, :);
        x = stint_data.TyreLife;
        y = stint_data.LapTimeSeconds;
        
        if iscell(stint_data.Compound)
            current_compound = stint_data.Compound{1};
        else
            current_compound = stint_data.Compound(1);
        end
        
        fprintf('\n--- Stint %d (%s compound, %d laps) ---\n', ...
                target_stint, current_compound, length(x));
        
        max_possible_degree = min(3, length(x) - 1);  
        if max_possible_degree < 1
            fprintf('  Not enough points for polynomial fitting (need at least 2)\n');
            continue;
        end
        
        fprintf('  Available points: %d, Maximum polynomial degree: %d\n', length(x), max_possible_degree);
        
        figure('Position', [100 + 200*i, 100, 1200, 900], ...
               'Name', sprintf('Stint %d - Numerical Analysis', target_stint));
        
        % 1. Raw data and polynomial fits
        subplot(3, 3, 1);
        plot(x, y, 'ko', 'MarkerSize', 6, 'LineWidth', 1.5, 'DisplayName', 'Raw Data');
        grid on;
        hold on;
        
        colors = ['r', 'b', 'g'];
        rmse_values = [];
        r_squared_values = [];
        degrees_to_fit = 1:max_possible_degree;
        
        for j = 1:length(degrees_to_fit)
            degree = degrees_to_fit(j);
            
            if degree >= length(x)
                fprintf('  Skipping degree %d - requires at least %d points\n', degree, degree+1);
                continue;
            end
            
            [p, S] = polyfit(x, y, degree);
            y_fit = polyval(p, x);
            
            residuals = y - y_fit;
            rmse = sqrt(mean(residuals.^2));
            ss_res = sum(residuals.^2);
            ss_tot = sum((y - mean(y)).^2);
            r_squared = 1 - (ss_res / ss_tot);
            
            rmse_values = [rmse_values, rmse];
            r_squared_values = [r_squared_values, r_squared];

            x_dense = linspace(min(x), max(x), 100);
            y_fit_dense = polyval(p, x_dense);
            plot(x_dense, y_fit_dense, [colors(j) '-'], 'LineWidth', 2, ...
                 'DisplayName', sprintf('Degree %d (R²=%.3f)', degree, r_squared));
            grid on;
            fprintf('  Degree %d: RMSE=%.4f, R²=%.4f\n', degree, rmse, r_squared);
        end
        
        % 2. Cubic spline interpolation
        subplot(3, 3, 2);
        [x_sorted, sort_idx] = sort(x);
        y_sorted = y(sort_idx);
        
        pp = spline(x_sorted, y_sorted);
        x_dense = linspace(min(x_sorted), max(x_sorted), 100);
        y_spline = ppval(pp, x_dense);
        
        plot(x, y, 'ko', 'MarkerSize', 6, 'DisplayName', 'Raw Data');
        hold on;
        plot(x_dense, y_spline, 'm-', 'LineWidth', 2, 'DisplayName', 'Cubic Spline');
        xlabel('Tyre Life (laps)');
        ylabel('Lap Time (seconds)');
        title('Cubic Spline Interpolation');
        legend('Location', 'best');
        grid on;
        
        y_spline_orig = ppval(pp, x_sorted);
        spline_rmse = sqrt(mean((y_sorted - y_spline_orig).^2));
        spline_ss_res = sum((y_sorted - y_spline_orig).^2);
        spline_r_squared = 1 - (spline_ss_res / sum((y_sorted - mean(y_sorted)).^2));
        fprintf('  Cubic Spline: RMSE=%.4f, R²=%.4f\n', spline_rmse, spline_r_squared);
        
        % 3. Model comparison
        subplot(3, 3, 3);
        
        model_names = cell(1, length(degrees_to_fit) + 1);
        degree_names = {'Linear', 'Quadratic', 'Cubic'};
        for j = 1:length(degrees_to_fit)
            if degrees_to_fit(j) <= length(degree_names)
                model_names{j} = degree_names{degrees_to_fit(j)};
            else
                model_names{j} = sprintf('Degree %d', degrees_to_fit(j));
            end
        end
        model_names{end} = 'Spline';
        
        all_rmse = [rmse_values, spline_rmse];
        
        bar(all_rmse);
        set(gca, 'XTickLabel', model_names);
        ylabel('RMSE (seconds)');
        title('Model Comparison - RMSE');
        grid on;
        
        % 4. Residual analysis
        if ~isempty(rmse_values)
            [~, best_idx] = min(rmse_values);
            best_degree = degrees_to_fit(best_idx);
            p_best = polyfit(x, y, best_degree);
            y_fit_best = polyval(p_best, x);
            residuals = y - y_fit_best;
            
            subplot(3, 3, 4);
            plot(x, residuals, 'ro-', 'MarkerSize', 4, 'LineWidth', 1);
            hold on;
            plot([min(x), max(x)], [0, 0], 'k--', 'LineWidth', 1);
            xlabel('Tyre Life (laps)');
            ylabel('Residual (seconds)');
            title(sprintf('Residuals - Degree %d Polynomial', best_degree));
            grid on;
        else
            subplot(3, 3, 4);
            text(0.5, 0.5, 'No polynomial fits available', 'HorizontalAlignment', 'center');
            title('Residuals - No Data');
            axis off;
        end
        
        % 5. Degradation rate 
        subplot(3, 3, 5);
        [degradation_rate, x_rate] = calculate_degradation_rate(x_sorted, y_sorted);
        plot(x_rate, degradation_rate * 10, 'b-', 'LineWidth', 2);
        xlabel('Tyre Life (laps)');
        ylabel('Degradation Rate (s/lap × 10)');
        title('Tire Degradation Rate');
        grid on;
        
        % 6. Prediction vs actual
        subplot(3, 3, 6);
        if ~isempty(rmse_values)
            plot(y, y_fit_best, 'bo', 'MarkerSize', 5);
            hold on;
            plot([min(y), max(y)], [min(y), max(y)], 'r--', 'LineWidth', 1);
            xlabel('Actual Lap Time (s)');
            ylabel('Predicted Lap Time (s)');
            title('Prediction vs Actual');
            grid on;
            axis equal;
        else
            text(0.5, 0.5, 'No polynomial fits available', 'HorizontalAlignment', 'center');
            title('Prediction vs Actual - No Data');
            axis off;
        end
        
        % 7. R-squared comparison
        subplot(3, 3, 7);
        if ~isempty(r_squared_values)
            all_r_squared = [r_squared_values, spline_r_squared];
            bar(all_r_squared);
            set(gca, 'XTickLabel', model_names);
            ylabel('R-squared');
            ylim([0, 1]);
            title('Model Comparison - R²');
            grid on;
        else
            text(0.5, 0.5, 'No R² values available', 'HorizontalAlignment', 'center');
            title('R² Comparison - No Data');
            axis off;
        end
        
        % 8. Polynomial coefficients
        subplot(3, 3, 8);
        if ~isempty(degrees_to_fit)
            max_coeffs = max(degrees_to_fit) + 1;
            coeff_matrix = zeros(length(degrees_to_fit), max_coeffs);
            
            for j = 1:length(degrees_to_fit)
                degree = degrees_to_fit(j);
                p = polyfit(x, y, degree);
                coeff_matrix(j, end-degree:end) = p;  
            end
            
            imagesc(coeff_matrix);
            colorbar;
            
            x_labels = cell(1, max_coeffs);
            for j = 1:max_coeffs
                power = max_coeffs - j;
                if power > 1
                    x_labels{j} = sprintf('x^%d', power);
                elseif power == 1
                    x_labels{j} = 'x';
                else
                    x_labels{j} = 'const';
                end
            end
            
            set(gca, 'XTick', 1:max_coeffs, 'XTickLabel', x_labels);
            
            y_labels = cell(1, length(degrees_to_fit));
            for j = 1:length(degrees_to_fit)
                y_labels{j} = sprintf('Deg %d', degrees_to_fit(j));
            end
            set(gca, 'YTick', 1:length(degrees_to_fit), 'YTickLabel', y_labels);
            
            title('Polynomial Coefficients');
        else
            text(0.5, 0.5, 'No polynomial fits available', 'HorizontalAlignment', 'center');
            title('Coefficients - No Data');
            axis off;
        end
        
        % 9. Convergence analysis
        subplot(3, 3, 9);
        if length(x) >= 6  
            sample_sizes = round(linspace(4, length(x), 5));  
            convergence_errors = zeros(length(sample_sizes), length(degrees_to_fit));
            
            for j = 1:length(sample_sizes)
                sample_idx = 1:min(sample_sizes(j), length(x));
                x_sample = x(sample_idx);
                y_sample = y(sample_idx);
                
                for k = 1:length(degrees_to_fit)
                    degree = degrees_to_fit(k);
                    if degree < length(x_sample)
                        p_sample = polyfit(x_sample, y_sample, degree);
                        y_fit_sample = polyval(p_sample, x_sample);
                        convergence_errors(j, k) = sqrt(mean((y_sample - y_fit_sample).^2));
                    else
                        convergence_errors(j, k) = NaN;
                    end
                end
            end
            
            plot(sample_sizes, convergence_errors, 'o-', 'LineWidth', 2);
            xlabel('Sample Size');
            ylabel('RMSE (seconds)');
            title('Convergence Analysis');
            
            legend_labels = cell(1, length(degrees_to_fit));
            for k = 1:length(degrees_to_fit)
                legend_labels{k} = sprintf('Degree %d', degrees_to_fit(k));
            end
            legend(legend_labels, 'Location', 'best');
            grid on;
        else
            text(0.5, 0.5, 'Insufficient data for convergence analysis', 'HorizontalAlignment', 'center');
            title('Convergence - Need ≥6 points');
            axis off;
        end
    end
    
    fprintf('\nFull numerical analysis complete!\n');
end

function [rate, x_out] = calculate_degradation_rate(x, y)
    if length(x) < 2
        rate = [];
        x_out = [];
        return;
    end
    
    rate = zeros(size(x));
    x_out = x;
    
    rate(1) = (y(2) - y(1)) / (x(2) - x(1));
    
    for i = 2:length(x)-1
        rate(i) = (y(i+1) - y(i-1)) / (x(i+1) - x(i-1));
    end
    
    rate(end) = (y(end) - y(end-1)) / (x(end) - x(end-1));
    
    window_size = min(3, length(rate));
    if window_size > 1
        rate = movmean(rate, window_size);
    end
end