<script>
    import { onMount } from 'svelte';
    import { derived } from 'svelte/store';
    import '$lib/style.css';
    
    // Import Lucide icons
    import { 
        Search, Target, BarChart3, CheckSquare, Star, FileText,
        Zap, Users, Bot, ArrowRight, Copy, RefreshCw, Eye,
        Settings, HelpCircle, Lightbulb, Play, ChevronDown,
        ChevronRight, AlertTriangle, CheckCircle, XCircle,
        ArrowDown, Hash, FileEdit, Highlighter,
        Sparkles, GitBranch, Layers, TestTube, Activity,
        TrendingUp, Clock, Gauge, Shield, Info, AlertCircle,
        FileOutput
    } from 'lucide-svelte';
    
    // Import all the stores and functions from the external script
    import {
        // Stores
        inputText, isProcessing, currentStep, error, results, statistics,
        multiResults, allResults, showMultiResults, availableModels, currentModel,
        selectedModel, useEnhanced, backendStatus, processingMode,
        detectionResults, isDetecting, detectionMode, selectedDetectionModel,
        detectionThreshold, segmentLength, availableDetectionModels,
        showDetectionResults, combinedResults, showCombinedResults,
        toastMessage, toastType, showToastFlag,
        
        // Enhanced AI Detection features
        lineDetectionResults, highlightedText,
        detectionFormat, useAllDetectionModels, topNModels, detectionCriteria,
        minLineLength,
        
        // Functions
        copyToClipboard, loadBackendInfo, humanizeWithSingleModel,
        loadDetectionModels, detectAIText, humanizeAndCheck,
        
        // Enhanced detection functions
        detectAILines, highlightAIText,
        detectWithAllModels, detectWithSelectedModels, detectWithTopModels,
        getDetectionModelInfo, getRecommendedDetectionModel,
        
        // Add the missing function
        validateDetectionInput, showToast,
        
        // Import the new humanization model info function
        getHumanizationModelInfo, getRecommendedHumanizationModel
    } from '$lib/script.js';

    // New stores for enhanced configuration
    import { writable } from 'svelte/store';
    const selectedDetectionModels = writable([]);
    const showAdvancedConfig = writable(false);
    const showDetectionHelp = writable(false);
    const showHumanizationHelp = writable(false);

    // Remove the selectedHumanizationModels store since we don't need it for radio buttons
    // const selectedHumanizationModels = writable([]);

    // Derived stores for computed values
    const characterCount = derived(inputText, $inputText => $inputText.length);
    const wordCount = derived(inputText, $inputText => 
        $inputText.trim().split(/\s+/).filter(word => word.length > 0).length
    );

    // Get detection model info
    const detectionModelInfo = getDetectionModelInfo();
    // Get humanization model info
    const humanizationModelInfo = getHumanizationModelInfo();

    // Handler functions that pass the reactive values to the imported functions
    const handleHumanizeWithSingleModel = () => {
        humanizeWithSingleModel($inputText, $selectedModel, $useEnhanced);
    };

    const handleDetectAIText = () => {
        const options = {
            selectedModel: $selectedDetectionModel,
            segmentLength: $segmentLength,
            useAllModels: $useAllDetectionModels,
            topN: $topNModels,
            criteria: $detectionCriteria,
            selectedModels: $detectionMode === 'selected' ? $selectedDetectionModels : 
                           $useAllDetectionModels ? $availableDetectionModels.map(m => m.name) : 
                           [$selectedDetectionModel]
        };
        detectAIText($inputText, $detectionMode, $detectionThreshold, options);
    };

    const handleDetectAILines = () => {
        detectAILines($inputText, $detectionThreshold, $minLineLength);
    };

    const handleHighlightAIText = () => {
        highlightAIText($inputText, $detectionThreshold, $detectionFormat);
    };

    const handleDetectWithAllModels = () => {
        detectWithAllModels($inputText, $detectionThreshold);
    };

    const handleDetectWithTopModels = () => {
        detectWithTopModels($inputText, $topNModels, $detectionCriteria, $detectionThreshold);
    };

    const handleHumanizeAndCheck = () => {
        humanizeAndCheck($inputText, $useEnhanced, $selectedModel, $detectionThreshold);
    };

    // Toggle detection model selection
    const toggleDetectionModel = (modelName) => {
        selectedDetectionModels.update(models => {
            if (models.includes(modelName)) {
                return models.filter(m => m !== modelName);
            } else {
                return [...models, modelName];
            }
        });
    };

    // Simplify the recommendation functions
    const setRecommendedHumanizationModels = (criteria) => {
        const recommended = getRecommendedHumanizationModel(criteria);
        selectedModel.set(recommended);
    };

    onMount(() => {
        try {
            loadBackendInfo();
            loadDetectionModels();
            // Set default selected detection model
            selectedDetectionModels.set([getRecommendedDetectionModel('performance')]);
            // Set default selected humanization model - much simpler!
            selectedModel.set(getRecommendedHumanizationModel('performance'));
        } catch (err) {
            console.error('Failed to initialize:', err);
        }
    });
</script>

<svelte:head>
    <title>VHumanize</title>
    <meta name="description" content="Transform AI-generated text into natural, human-like content and detect AI-generated text" />
</svelte:head>

<!-- Toast Notification -->
{#if $showToastFlag}
    <div class="toast toast--{$toastType}">
        <div class="toast__content">
            {$toastMessage}
        </div>
    </div>
{/if}

<div class="app">
    <!-- Action Navigation Bar with Brand -->
    <nav class="nav-bar">
        <div class="nav-container">
            <div class="nav-brand">
                <h1 class="brand-title">AI humnaizeRRRRR</h1>
                {#if $backendStatus}
                
                    <div class="status-dot" class:status-dot--connected={$backendStatus.status === 'healthy'}></div>
                {/if}
            </div>

            <div class="nav-sections">
                <!-- AI Detection Actions -->
                

                <!-- Advanced Analysis -->
                

                <!-- Text Humanization -->
                <div class="nav-section">
                    <div class="nav-section__title">Humanization</div>
                    <div class="nav-buttons">
                        
                        
                        <button 
                            class="nav-btn nav-btn--humanize" 
                            on:click={handleHumanizeWithSingleModel} 
                            disabled={$isProcessing || !$inputText.trim()}
                            title="Standard humanization"
                        >
                            {#if $isProcessing && $processingMode === 'single'}
                                <div class="spinner"></div>
                                {$currentStep === 'paraphrasing' ? 'Paraphrasing...' : 
                                 $currentStep === 'rewriting' ? 'Rewriting...' : 'Processing...'}
                            {:else}
                                <Target size={16} />
                                Standard
                            {/if}
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <main class="main">
        
            <!-- Configuration Sidebar (Only Config Options) -->
            

            <!-- Right Content Area -->
            <div class="content">
                <!-- Input Section -->
                <section class="input-section">
                    <div class="input-header">
                        <label class="input-label">
                            <FileEdit size={18} class="inline-icon" />
                            Enter AI-generated text to humanize
                        </label>
                        <div class="stats">
                            {$characterCount} / 50,000 chars • {$wordCount} words
                        </div>
                    </div>
                    
                    <textarea
                        bind:value={$inputText}
                        placeholder="Paste your AI-generated text here..."
                        class="textarea"
                        rows="15"
                        maxlength="50000"
                    ></textarea>
                </section>

                <!-- Error Display -->
                {#if $error}
                    <div class="error">
                        <AlertTriangle size={16} class="error__icon" />
                        {$error}
                    </div>
                {/if}

                <!-- Line Detection Results -->
                {#if $lineDetectionResults && $lineDetectionResults.line_results}
                    <section class="results">
                        <h2 class="results__title">Line Detection Results</h2>
                        <div class="detection-summary">
                            <div class="detection-stats">
                                <span class="stat">AI Lines: {$lineDetectionResults.statistics.ai_generated_lines}</span>
                                <span class="stat">Total Lines: {$lineDetectionResults.statistics.total_lines_analyzed}</span>
                                <span class="stat">AI Percentage: {$lineDetectionResults.statistics.ai_percentage.toFixed(1)}%</span>
                            </div>
                        </div>
                        
                        <div class="line-results">
                            {#each $lineDetectionResults.line_results as line, index}
                                <div class="line-item" class:ai-line={line.is_ai_generated}>
                                    <div class="line-header">
                                        <span class="line-number">Line {index + 1}</span>
                                        <span class="line-prediction" class:ai-detected={line.is_ai_generated}>
                                            {line.is_ai_generated ? 'AI' : 'Human'} ({(line.ai_probability * 100).toFixed(1)}%)
                                        </span>
                                    </div>
                                    <div class="line-text">{line.text}</div>
                                </div>
                            {/each}
                        </div>
                    </section>
                {/if}

                <!-- Fixed Highlighted Text Results -->
                {#if $highlightedText}
                    <section class="results">
                        <h2 class="results__title">Highlighted AI Text</h2>
                        <div class="detection-summary">
                            <div class="detection-stats">
                                <span class="stat">Format: {$detectionFormat}</span>
                                <span class="stat">Threshold: {$detectionThreshold}</span>
                            </div>
                        </div>
                        <div class="highlighted-content">
                            {#if $detectionFormat === 'html'}
                                <!-- Safely render HTML with proper styling -->
                                <div class="highlighted-html">
                                    {@html $highlightedText}
                                </div>
                            {:else if $detectionFormat === 'markdown'}
                                <!-- Fixed markdown parsing -->
                                <div class="highlighted-markdown">
                                    {#each $highlightedText.split(/(\*\*[^*]+\*\*)/) as part, i}
                                        {#if part.match(/^\*\*.*\*\*$/)}
                                            <mark class="ai-highlight">{part.slice(2, -2)}</mark>
                                        {:else if part.trim()}
                                            <span>{part}</span>
                                        {/if}
                                    {/each}
                                </div>
                            {:else}
                                <!-- Fixed plain text with bracket highlighting -->
                                <div class="highlighted-plain">
                                    {#each $highlightedText.split(/(\[[^\]]+\])/) as part, i}
                                        {#if part.match(/^\[.*\]$/)}
                                            <mark class="ai-highlight">{part.slice(1, -1)}</mark>
                                        {:else if part.trim()}
                                            <span>{part}</span>
                                        {/if}
                                    {/each}
                                </div>
                            {/if}
                        </div>
                        <div class="highlight-actions">
                            <button class="copy-btn" on:click={() => copyToClipboard($highlightedText)}>
                                <Copy size={14} />
                                Copy Highlighted Text
                            </button>
                        </div>
                    </section>
                {/if}

                <!-- AI Detection Results -->
                {#if $showDetectionResults && $detectionResults}
                    <section class="results">
                        <h2 class="results__title">AI Detection Results</h2>
                        
                        <div class="detection-summary">
                            <div class="detection-main">
                                <div class="prediction-badge" class:ai-detected={$detectionResults.is_ai_generated} class:human-detected={!$detectionResults.is_ai_generated}>
                                    {$detectionResults.prediction || ($detectionResults.is_ai_generated ? 'AI-Generated' : 'Human-Written')}
                                </div>
                                <div class="confidence-meter">
                                    <div class="confidence-label">
                                        <Gauge size={14} />
                                        Confidence: {($detectionResults.confidence || $detectionResults.ai_probability || 0).toFixed(3)}
                                    </div>
                                    <div class="confidence-bar">
                                        <div 
                                            class="confidence-fill" 
                                            class:ai-confidence={$detectionResults.is_ai_generated}
                                            style="width: {(($detectionResults.confidence || $detectionResults.ai_probability || 0) * 100)}%"
                                        ></div>
                                    </div>
                                </div>
                            </div>

                            <div class="detection-stats">
                                {#if $detectionResults.ai_probability !== undefined}
                                    <span class="stat">AI: {($detectionResults.ai_probability * 100).toFixed(1)}%</span>
                                {/if}
                                {#if $detectionResults.human_probability !== undefined}
                                    <span class="stat">Human: {($detectionResults.human_probability * 100).toFixed(1)}%</span>
                                {/if}
                                <span class="stat">Mode: {$detectionResults.mode}</span>
                                <span class="stat">Length: {$detectionResults.text_length || $inputText.length} chars</span>
                            </div>
                        </div>

                        <!-- Detailed Results based on mode -->
                        {#if $detectionResults.mode === 'ensemble' && $detectionResults.individual_results}
                            <div class="ensemble-details">
                                <h4>Individual Model Results</h4>
                                <div class="model-results">
                                    {#each $detectionResults.individual_results as result}
                                        <div class="model-result">
                                            <div class="model-name">{result.model_used}</div>
                                            <div class="model-prediction" class:ai-result={result.ai_probability > 0.5}>
                                                {(result.ai_probability * 100).toFixed(1)}% AI
                                            </div>
                                        </div>
                                    {/each}
                                </div>
                            </div>
                        {/if}

                        {#if $detectionResults.mode === 'segments' && $detectionResults.segment_results}
                            <div class="segment-details">
                                <h4>Segment Analysis</h4>
                                <div class="segment-stats">
                                    <span class="badge">Total: {$detectionResults.total_segments}</span>
                                    <span class="badge">Consistency: {($detectionResults.consistency * 100).toFixed(1)}%</span>
                                    <span class="badge">Segment Length: {$detectionResults.segment_length_used}</span>
                                </div>
                                <div class="segment-results">
                                    {#each $detectionResults.segment_results as segment, index}
                                        <div class="segment-item">
                                            <div class="segment-header">
                                                <span class="segment-number"><Hash size={14} />#{index + 1}</span>
                                                <span class="segment-prediction" class:ai-segment={segment.is_ai_generated}>
                                                    {segment.prediction} ({(segment.ai_probability * 100).toFixed(1)}%)
                                                </span>
                                            </div>
                                            <div class="segment-text">
                                                {segment.text.substring(0, 100)}...
                                            </div>
                                        </div>
                                    {/each}
                                </div>
                            </div>
                        {/if}
                    </section>
                {/if}

                <!-- Combined Results -->
                {#if $showCombinedResults && $combinedResults}
                    <section class="results">
                        <h2 class="results__title">Humanization & Detection Results</h2>
                        
                        <div class="combined-summary">
                            <div class="improvement-badge" class:improved={$combinedResults.improvement.detection_improved} class:not-improved={!$combinedResults.improvement.detection_improved}>
                                {#if $combinedResults.improvement.detection_improved}
                                    <CheckCircle size={16} />
                                    Detection Improved!
                                {:else}
                                    <XCircle size={16} />
                                    No Improvement
                                {/if}
                            </div>
                            
                            <div class="improvement-stats">
                                <span>
                                    Reduction: {($combinedResults.improvement.ai_probability_reduction * 100).toFixed(1)}%
                                </span>
                                <span>
                                    Improvement: {$combinedResults.improvement.percentage_improvement.toFixed(1)}%
                                </span>
                            </div>
                        </div>

                        <div class="before-after">
                            <div class="detection-comparison">
                                <div class="before-detection">
                                    <h4>Before Humanization</h4>
                                    <div class="detection-result">
                                        <div class="prediction-small" class:ai-detected={$combinedResults.original_detection.is_ai_generated}>
                                            {$combinedResults.original_detection.prediction}
                                        </div>
                                        <div class="probability">AI: {($combinedResults.original_detection.ai_probability * 100).toFixed(1)}%</div>
                                    </div>
                                </div>

                                <div class="after-detection">
                                    <h4>After Humanization</h4>
                                    <div class="detection-result">
                                        <div class="prediction-small" class:ai-detected={$combinedResults.humanized_detection.is_ai_generated} class:human-detected={!$combinedResults.humanized_detection.is_ai_generated}>
                                            {$combinedResults.humanized_detection.prediction}
                                        </div>
                                        <div class="probability">AI: {($combinedResults.humanized_detection.ai_probability * 100).toFixed(1)}%</div>
                                    </div>
                                </div>
                            </div>

                            <div class="text-comparison">
                                <div class="text-before">
                                    <div class="text-header">
                                        <h4>Original Text</h4>
                                        <button class="copy-btn" on:click={() => copyToClipboard($combinedResults.original_text)}>
                                            <Copy size={14} />
                                            Copy
                                        </button>
                                    </div>
                                    <div class="text-content">
                                        {$combinedResults.original_text}
                                    </div>
                                </div>

                                <div class="text-after">
                                    <div class="text-header">
                                        <h4>Humanized Text</h4>
                                        <button class="copy-btn copy-btn--primary" on:click={() => copyToClipboard($combinedResults.humanized_text)}>
                                            <Copy size={14} />
                                            Copy
                                        </button>
                                    </div>
                                    <div class="text-content">
                                        {$combinedResults.humanized_text}
                                    </div>
                                </div>
                            </div>
                        </div>
                    </section>
                {/if}

                <!-- Single Pipeline Result -->
                {#if $results.final && !$showMultiResults}
                    <section class="results">
                        <h2 class="results__title">Humanized Text</h2>
                        
                        <!-- Show both steps -->
                        <div class="pipeline-results">
                            {#if $results.paraphrased}
                                <div class="step-result">
                                    <div class="step-result__header">
                                        <h3>Step 1: Paraphrased</h3>
                                        <button class="copy-btn" on:click={() => copyToClipboard($results.paraphrased)}>
                                            <Copy size={14} />
                                            Copy
                                        </button>
                                    </div>
                                    <div class="step-result__text">
                                        {$results.paraphrased}
                                    </div>
                                </div>
                            {/if}

                            <div class="step-result step-result--final">
                                <div class="step-result__header">
                                    <h3>Step 2: Final Humanized Text</h3>
                                    <button class="copy-btn copy-btn--primary" on:click={() => copyToClipboard($results.final)}>
                                        <Copy size={14} />
                                        Copy Final
                                    </button>
                                </div>
                                <div class="step-result__text">
                                    {$results.final}
                                </div>
                                
                                {#if $statistics && Object.keys($statistics).length > 0}
                                    <div class="quick-stats">
                                        <span>
                                            {$statistics.original_length || 0} → {$statistics.paraphrased_length || 0} → {$statistics.final_length || $statistics.rewritten_length || 0} chars
                                        </span>
                                        {#if $statistics.model_used}
                                            <span>• Model: {$statistics.model_used}</span>
                                        {/if}
                                        {#if $statistics.enhanced_rewriting_used}
                                            <span>• Enhanced rewriting</span>
                                        {/if}
                                    </div>
                                {/if}
                            </div>
                        </div>
                    </section>
                {/if}
            </div>
        
    </main>
</div>

<style>
    .inline-icon {
        display: inline-block;
        vertical-align: middle;
        margin-right: 0.25rem;
    }
    
    /* Enhanced model selection styles */
    .model-badge {
        display: inline-block;
        padding: 2px 6px;
        border-radius: 3px;
        font-size: 10px;
        font-weight: 600;
        text-transform: uppercase;
        margin-left: 8px;
    }
    
    .model-badge--t5 {
        background: #e3f2fd;
        color: #1565c0;
    }
    
    .model-badge--transformer {
        background: #f3e5f5;
        color: #7b1fa2;
    }
    
    .model-ratings {
        display: flex;
        flex-direction: column;
        gap: 4px;
        margin: 8px 0;
    }
    
    .model-rating {
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-size: 12px;
    }
    
    .rating-label {
        font-weight: 500;
        color: var(--text-secondary);
    }
    
    .rating-stars {
        font-family: monospace;
        color: #ffc107;
        font-size: 11px;
        letter-spacing: 1px;
    }
    
    .model-type-badge {
        background: var(--surface-2);
        color: var(--text-secondary);
        padding: 2px 6px;
        border-radius: 10px;
        font-size: 10px;
        font-weight: 500;
        text-transform: capitalize;
    }
    
    .model-status {
        font-size: 11px;
        font-weight: 600;
        padding: 2px 6px;
        border-radius: 10px;
    }
    
    .model-status--loaded {
        background: #e8f5e8;
        color: #2e7d32;
    }
    
    .model-status--available {
        background: #fff3e0;
        color: #ef6c00;
    }
    
    .model-recommendation {
        margin-top: 6px;
        font-size: 11px;
        font-weight: 600;
        color: var(--accent);
        text-align: center;
        padding: 4px;
        background: var(--accent-bg);
        border-radius: 4px;
    }
    
    .selection-summary {
        margin-top: 16px;
        padding: 12px;
        background: var(--surface-1);
        border-radius: 8px;
        border: 1px solid var(--border);
    }
    
    .selected-model {
        margin-bottom: 8px;
        font-size: 14px;
    }
    
    .selected-model-details {
        display: flex;
        flex-wrap: wrap;
        gap: 12px;
        font-size: 12px;
        color: var(--text-secondary);
    }
    
    .detail-item {
        display: flex;
        align-items: center;
        gap: 4px;
    }
    
    .quick-select {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
        gap: 8px;
        margin-bottom: 16px;
    }
    
    .quick-select .btn {
        font-size: 12px;
        padding: 6px 8px;
        white-space: nowrap;
    }
</style>

