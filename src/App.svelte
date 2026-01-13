<div class="container">
	<aside class="sidebar">
		<ol>
			<li>Project Ideas</li>
			<li>Meeting Minutes</li>
			<li>Todo List</li>
			<li>Code Snippets</li>
			<li>Design Mockups</li>
			<li>Research Notes</li>
			<li>Bug Reports</li>
			<li>Feature Requests</li>
			<li>API Documentation</li>
			<li>Deployment Checklist</li>
			<li>Testing Procedures</li>
			<li>Performance Metrics</li>
			<li>Code Review Feedback</li>
			<li>Team Retrospective</li>
			<li>Onboarding Guide</li>
			<li>Meeting Agendas</li>
			<li>Client Feedback</li>
			<li>Marketing Strategies</li>
			<li>Budget Planning</li>
			<li>Risk Assessment</li>
			<li>Competitor Analysis</li>
			<li>Product Roadmap</li>
			<li>Sales Proposals</li>
			<li>Customer Support Logs</li>
			<li>Training Materials</li>
			<li>Event Planning</li>
		</ol>
	</aside>

	<main class="editor">Editor Area</main>
</div>

<style>
	.container {
		height: 100vh;
		display: flex;
		align-items: stretch;
	}

	/* SIDEBAR */

	.sidebar {
		height: 100%;
		width: 400px;
		background: blanchedalmond;
		display: flex;
		justify-content: left;
		flex-direction: column;
		border-right: 2px solid #ccc;
	}

	.sidebar ol {
		overflow: scroll;
	}

	.sidebar ol li {
		padding: 10px 15px;
		cursor: pointer;
		border-bottom: 1px #ccc solid;
		transition: background 0.3s;
	}

	.sidebar ol li:hover {
		background: #f0e68c;
	}

	/* EDITOR */

	.editor {
		height: 100%;
		width: 100%;
		background: burlywood;
	}
</style>
