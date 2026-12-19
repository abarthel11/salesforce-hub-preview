# Reference control inventory

Automatically extracted from **mockup.js** (line numbers refer to the bundled standalone JS). This is a source-anchor inventory, including repeated and dynamic elements, not a count of unique rendered controls. Some expressions are assembled dynamically; consult the exact source and rendered HTML state for full copy and conditional behavior. The source file wins on exact default labels, dimensions and colors; the implementation playbook wins on real-world safety and orchestration. Fill out the accompanying Traceability_Ledger.csv as the agent implements; add rows for live-only states, accessibility, integration settings, errors and new controls.

**502 source anchors** across 17 categories.

- state-definition: 10
- html-button: 13
- toast: 37
- btn: 90
- html-select: 15
- pill: 54
- html-table: 7
- html-th: 35
- heading: 13
- html-input: 23
- notice: 35
- kv: 73
- check: 34
- modal: 23
- html-label: 31
- html-textarea: 6
- disabledBtn: 3

## Dark theme revision 3

The original UI anchors and IDs remain stable. The current CSS darkens the shell, header, card surfaces, controls, tables, dialogs, pills, notices and status indicators; see the six THEME requirements in the ledger and Prompt 03. Only styling changed, not interaction semantics.

## Exact UI calls and markup anchors

| ID | JS line | Area | Type | Expression / opening tag |
|---|---:|---|---|---|
| UI-0001 | 5 | roles | state-definition | `const roles=['Developer','Code Reviewer','QA Tester','UAT Tester','Release Manager'];` |
| UI-0002 | 6 | stages | state-definition | `const stages=['Assigned','In Development','In Code Review','Review Approved','Ready for QA','QA Passed','Ready for UAT','Ready for Release','Scheduled for Release','Released','Done'];` |
| UI-0003 | 15 | jiraTypes | state-definition | `const jiraTypes=['Story','Bug','Task','Tech Debt'];` |
| UI-0004 | 16 | jiraFields | state-definition | `const jiraFields=[` |
| UI-0005 | 29 | defaultJiraConfig | state-definition | `function defaultJiraConfig(){const profiles={};jiraTypes.forEach(type=>{let fields={};jiraFields.forEach(f=>fields[f.key]='Optional');fields.description='Required';fields.criteria=type==='Story'?'Required':'Optional';fields.priority='Required';['repro','expected','actual'].forEach(k=>fields[k]=type==='Bug'?'Required':'Hidden');profiles[type]={enabled:true,priority:type==='Bug'?'High':'Medium',read… (see source/CSV)` |
| UI-0006 | 47 | btn | html-button | `<button class="btn '+style+'" onclick="'+action+'">` |
| UI-0007 | 48 | disabledBtn | html-button | `<button class="btn primary" disabled>` |
| UI-0008 | 57 | setRole | toast | `toast('Viewing as '+role)` |
| UI-0009 | 59 | modal | btn | `btn('Close','closeModal()')` |
| UI-0010 | 59 | modal | html-button | `<button class="close" onclick="closeModal()" aria-label="Close">` |
| UI-0011 | 60 | sections | state-definition | `const sections=[['WORKSPACE',[['Dashboard','dashboard'],['My Work','ticket'],['Backlog','backlog']]],['DELIVERY',[['Pull Requests','pr'],['Promotions','promote'],['Testing','test'],['Deployments','deploy'],['Releases','release'],['Environment Matrix','matrix']]],['ADMINISTRATION',[['Activity','history'],['Integrations','plug'],['Project Settings','settings']]]];` |
| UI-0012 | 61 | nav | html-button | `<button class="nav '+(page===n\|\|page==='Work Item'&&n==='My Work'?'active':'')+'" onclick="go(\''+n+'\')">` |
| UI-0013 | 62 | render | html-button | `<button class="btn ghost menu-toggle" onclick="menuOpen=!menuOpen;render()" aria-label="Toggle menu">` |
| UI-0014 | 62 | render | html-button | `<button class="search" onclick="searchModal()">` |
| UI-0015 | 62 | render | html-button | `<button class="btn ghost desktop-only" onclick="go(\'Activity\')" aria-label="Notifications">` |
| UI-0016 | 62 | render | html-select | `<select aria-label="Demo role" class="role" onchange="setRole(this.value)">` |
| UI-0017 | 64 | demoStrip | btn | `btn('Demo scenarios','scenarioModal()','sm','settings')` |
| UI-0018 | 66 | table | pill | `pill(st(t),color(t))` |
| UI-0019 | 66 | table | pill | `pill(t.priority,t.priority==='High'?'amber':'neutral')` |
| UI-0020 | 66 | table | html-table | `<table>` |
| UI-0021 | 66 | table | html-th | `<th>` |
| UI-0022 | 66 | table | html-th | `<th>` |
| UI-0023 | 66 | table | html-th | `<th>` |
| UI-0024 | 66 | table | html-th | `<th>` |
| UI-0025 | 66 | table | html-th | `<th>` |
| UI-0026 | 68 | dashboard | heading | `heading('Delivery dashboard','Monitor work items, review queues and deployments across your Salesforce environments.',btn('Browse backlog','go(\'Backlog\')','','backlog')+btn('New promotion','go(\'Promotions\')','primary','promote'))` |
| UI-0027 | 68 | dashboard | btn | `btn('Browse backlog','go(\'Backlog\')','','backlog')` |
| UI-0028 | 68 | dashboard | btn | `btn('New promotion','go(\'Promotions\')','primary','promote')` |
| UI-0029 | 70 | dashboard | btn | `btn('Environment matrix','go(\'Environment Matrix\')','sm','matrix')` |
| UI-0030 | 71 | dashboard | btn | `btn('View all','go(\'My Work\')','sm')` |
| UI-0031 | 71 | dashboard | btn | `btn('View deployments','go(\'Deployments\')','sm')` |
| UI-0032 | 71 | dashboard | btn | `btn('All','go(\'Activity\')','sm')` |
| UI-0033 | 71 | dashboard | btn | `btn('Open release planning','go(\'Releases\')','sm')` |
| UI-0034 | 71 | dashboard | html-button | `<button class="shortcut" onclick="'+a+'">` |
| UI-0035 | 72 | work | heading | `heading('My work','Track Jira assignments from development through production.',btn('Pull from backlog','go(\'Backlog\')','primary','backlog')+btn('Environment matrix','go(\'Environment Matrix\')','','matrix'))` |
| UI-0036 | 72 | work | btn | `btn('Pull from backlog','go(\'Backlog\')','primary','backlog')` |
| UI-0037 | 72 | work | btn | `btn('Environment matrix','go(\'Environment Matrix\')','','matrix')` |
| UI-0038 | 72 | work | pill | `pill('Sprint 24','blue')` |
| UI-0039 | 72 | work | html-input | `<input class="field filter-input" placeholder="Search tickets…" value="'+esc(filter)+'" oninput="filter=this.value;renderWorkRows()">` |
| UI-0040 | 72 | work | html-select | `<select aria-label="Work scope" class="field" onchange="workScope=this.value;renderWorkRows()">` |
| UI-0041 | 72 | work | html-select | `<select aria-label="Status" class="field" onchange="stageFilter=this.value;renderWorkRows()">` |
| UI-0042 | 75 | timeline | state-definition | `function timeline(t){const active=t.stage===0?0:t.stage===1?1:t.stage<=3?2:t.stage<=5?3:t.stage<=8?4:5;return '<div class="timeline">'+['Assigned','Develop','Review','QA','UAT','Production'].map((n,i)=>'<div class="point '+(i<active\|\|t.stage===10?'done':i===active?'current':'')+'"><div class="point-circle">'+ic(i<active\|\|t.stage===10?'check':['ticket','code','pr','test','test','release'][i])+'</di… (see source/CSV)` |
| UI-0043 | 76 | nextLabels | state-definition | `const nextLabels=['Start development','Submit for review','Review pull request','Merge & deploy to QA','Record QA result','Promote to UAT','Record UAT result','Plan release','Open release','Verify production','Completed'];` |
| UI-0044 | 77 | nextDesc | state-definition | `const nextDesc=['Create a feature branch from production, provision a scratch org, and continue development in VS Code.','Simulate pushing your committed changes and creating a GitHub pull request with automated checks.','Review the proposed changes and simulated check results before approving.','Merge the approved pull request and deploy the exact revision to QA.','Run functional tests and record… (see source/CSV)` |
| UI-0045 | 78 | detail | btn | `btn('All work items','go(\'My Work\')','sm','ticket')` |
| UI-0046 | 78 | detail | heading | `heading('<span class="ticket-key" style="font-size:15px;display:block;margin-bottom:8px">'+t.id+'</span>'+esc(t.title),t.type+' · CRM Delivery · Sprint 24',pill(st(t),color(t))+btn('Jira preview','externalTicket(\''+t.id+'\')','','external'))` |
| UI-0047 | 78 | detail | pill | `pill(st(t),color(t))` |
| UI-0048 | 78 | detail | btn | `btn('Jira preview','externalTicket(\''+t.id+'\')','','external')` |
| UI-0049 | 79 | detail | notice | `notice('Release verified and Jira closed.','green','checkcircle')` |
| UI-0050 | 79 | detail | btn | `btn(t.failed?'Return to development':t.blocked?'Check dependency':nextLabels[stage],'next(\''+t.id+'\')','primary full-width',stage===0?'branch':stage===3?'deploy':stage===5?'promote':stage>=7?'release':'check')` |
| UI-0051 | 79 | detail | kv | `kv('Assignee','<div class="row"><span class="avatar">'+t.initials+'</span>'+esc(t.owner)+'</div>')` |
| UI-0052 | 79 | detail | kv | `kv('Priority',pill(t.priority,t.priority==='High'?'amber':'neutral'))` |
| UI-0053 | 79 | detail | pill | `pill(t.priority,t.priority==='High'?'amber':'neutral')` |
| UI-0054 | 79 | detail | kv | `kv('Jira status',pill(st(t),color(t)))` |
| UI-0055 | 79 | detail | pill | `pill(st(t),color(t))` |
| UI-0056 | 79 | detail | kv | `kv('Repository','<span class="mono">crm-salesforce</span>')` |
| UI-0057 | 79 | detail | kv | `kv('Branch',stage>0?'<span class="mono">feature/'+t.id+'</span>':'Not created')` |
| UI-0058 | 79 | detail | kv | `kv('Dependency',t.dep?'<button class="btn sm" onclick="openTicket(\''+t.dep+'\')">'+t.dep+'</button>':'None')` |
| UI-0059 | 79 | detail | kv | `kv('Fix version',stage>=8?esc(t.fixVersion\|\|s.release?.version\|\|'v2.4.0'):'Unscheduled')` |
| UI-0060 | 79 | detail | kv | `kv('Story points',t.points===null?'Unestimated':t.points)` |
| UI-0061 | 79 | detail | kv | `kv('Epic',esc(t.epic\|\|'None'))` |
| UI-0062 | 79 | detail | kv | `kv('Reporter',esc(t.reporter))` |
| UI-0063 | 79 | detail | kv | `kv('Labels',esc(t.labels.join(', ')))` |
| UI-0064 | 79 | detail | btn | `btn('Return to backlog','returnBacklogModal(\''+t.id+'\')','sm full-width','refresh')` |
| UI-0065 | 79 | detail | check | `check('Jira assignment')` |
| UI-0066 | 79 | detail | check | `check('Feature branch & scratch org',stage>=1?'yes':'wait')` |
| UI-0067 | 79 | detail | check | `check('GitHub review approved',stage>=3?'yes':'wait')` |
| UI-0068 | 79 | detail | check | `check('Deployed to QA',stage>=4?'yes':'wait')` |
| UI-0069 | 79 | detail | check | `check('QA approval',stage>=5?'yes':t.failed==='QA'?'no':'wait')` |
| UI-0070 | 79 | detail | check | `check('Deployed to UAT',stage>=6?'yes':'wait')` |
| UI-0071 | 79 | detail | check | `check('UAT approval',stage>=7?'yes':t.failed==='UAT'?'no':'wait')` |
| UI-0072 | 79 | detail | check | `check('Production deployment',stage>=9?'yes':'wait')` |
| UI-0073 | 79 | detail | html-button | `<button class="tab '+(detailTab===x?'active':'')+'" onclick="detailTab=\''+x+'\';render()">` |
| UI-0074 | 79 | detail | html-button | `<button class="btn sm" onclick="openTicket(\''+t.dep+'\')">` |
| UI-0075 | 80 | detailContent | check | `check(esc(x),a>=5?'yes':'wait')` |
| UI-0076 | 80 | detailContent | notice | `notice(t.id+' requires <b>'+t.dep+'</b>. Promotion checks will verify that it is deployed or included.','amber','alert')` |
| UI-0077 | 80 | detailContent | notice | `notice('No known feature dependencies.','green','checkcircle')` |
| UI-0078 | 80 | detailContent | kv | `kv('Branch',a>0?'feature/'+t.id:'Not created')` |
| UI-0079 | 80 | detailContent | kv | `kv('Scratch org',a>0?'scratch-'+t.id.toLowerCase():'Not provisioned')` |
| UI-0080 | 80 | detailContent | kv | `kv('Base branch','main')` |
| UI-0081 | 80 | detailContent | kv | `kv('Dependency setup',a>0?'FFLib · Nebula Logger installed (simulated)':'Pending')` |
| UI-0082 | 80 | detailContent | btn | `btn('VS Code handoff','vscode(\''+t.id+'\')','primary','code')` |
| UI-0083 | 80 | detailContent | btn | `btn('Start development','next(\''+t.id+'\')','primary')` |
| UI-0084 | 80 | detailContent | pill | `pill(a>=2?'Changed':'Planned','blue')` |
| UI-0085 | 80 | detailContent | kv | `kv('PR','#'+(248+Number(t.id.split('-')[1])-124))` |
| UI-0086 | 80 | detailContent | kv | `kv('Source','feature/'+t.id)` |
| UI-0087 | 80 | detailContent | kv | `kv('Target','qa')` |
| UI-0088 | 80 | detailContent | kv | `kv('State',a>=4\|\|t.qaDeployFailed?'Merged':a>=3?'Approved':'Open')` |
| UI-0089 | 80 | detailContent | btn | `btn('GitHub preview','github(\''+t.id+'\')','','external')` |
| UI-0090 | 80 | detailContent | notice | `notice('A pull request will appear after development is submitted.')` |
| UI-0091 | 80 | detailContent | check | `check(x,a>=3?'yes':'wait')` |
| UI-0092 | 80 | detailContent | kv | `kv('QA',pill(t.failed==='QA'?'Failed':a>=5?'Passed':a>=4?'Ready':'Pending',t.failed==='QA'?'red':a>=5?'green':'neutral'))` |
| UI-0093 | 80 | detailContent | pill | `pill(t.failed==='QA'?'Failed':a>=5?'Passed':a>=4?'Ready':'Pending',t.failed==='QA'?'red':a>=5?'green':'neutral')` |
| UI-0094 | 80 | detailContent | kv | `kv('UAT',pill(t.failed==='UAT'?'Failed':a>=7?'Passed':a>=6?'Ready':'Pending',t.failed==='UAT'?'red':a>=7?'green':'neutral'))` |
| UI-0095 | 80 | detailContent | pill | `pill(t.failed==='UAT'?'Failed':a>=7?'Passed':a>=6?'Ready':'Pending',t.failed==='UAT'?'red':a>=7?'green':'neutral')` |
| UI-0096 | 81 | externalTicket | modal | `modal('Jira · '+id,'Simulated native tool view', '<div class="external-preview"><h3>'+esc(t.title)+'</h3>'+kv('Status',pill(st(t),color(t)))+kv('Assignee',esc(t.owner))+kv('Fix version',t.stage>=8?esc(t.fixVersion\|\|s.release?.version\|\|'v2.4.0'):'None')+(t.reporter?kv('Reporter',esc(t.reporter)):'')+'<p class="body-text" style="margin-top:14px">'+esc(t.desc)+'</p></div><p class="muted small" style=… (see source/CSV)` |
| UI-0097 | 81 | externalTicket | kv | `kv('Status',pill(st(t),color(t)))` |
| UI-0098 | 81 | externalTicket | pill | `pill(st(t),color(t))` |
| UI-0099 | 81 | externalTicket | kv | `kv('Assignee',esc(t.owner))` |
| UI-0100 | 81 | externalTicket | kv | `kv('Fix version',t.stage>=8?esc(t.fixVersion\|\|s.release?.version\|\|'v2.4.0'):'None')` |
| UI-0101 | 81 | externalTicket | kv | `kv('Reporter',esc(t.reporter))` |
| UI-0102 | 82 | github | modal | `modal('GitHub · Pull request #'+(248+Number(t.id.split('-')[1])-124),'Simulated native tool view','<div class="external-preview"><div class="between"><h3>'+esc(t.title)+'</h3>'+pill(t.stage>=4\|\|t.qaDeployFailed?'Merged':t.stage>=3?'Approved':'Open',t.stage>=3?'green':'blue')+'</div>'+kv('Compare','feature/'+id)+kv('Base','qa')+kv('Required checks',t.stage>=3?'Passed':'Awaiting review')+'</div><p c… (see source/CSV)` |
| UI-0103 | 82 | github | pill | `pill(t.stage>=4\|\|t.qaDeployFailed?'Merged':t.stage>=3?'Approved':'Open',t.stage>=3?'green':'blue')` |
| UI-0104 | 82 | github | kv | `kv('Compare','feature/'+id)` |
| UI-0105 | 82 | github | kv | `kv('Base','qa')` |
| UI-0106 | 82 | github | kv | `kv('Required checks',t.stage>=3?'Passed':'Awaiting review')` |
| UI-0107 | 82 | github | btn | `btn('Back to Hub review','closeModal();next(\''+id+'\')','primary')` |
| UI-0108 | 82 | github | btn | `btn('Close','closeModal()')` |
| UI-0109 | 83 | vscode | modal | `modal('Continue in VS Code','Development takes place in your existing IDE.',notice('This prototype does not open VS Code or create a real branch.')+'<div style="margin-top:16px" class="codeblock">git fetch origin<br>git switch feature/'+id+'<br>code .</div><p class="body-text" style="margin-top:14px">A real implementation would hand off the repository, branch and scratch org context to your prefer… (see source/CSV)` |
| UI-0110 | 83 | vscode | notice | `notice('This prototype does not open VS Code or create a real branch.')` |
| UI-0111 | 83 | vscode | btn | `btn('Back to work item','closeModal()')` |
| UI-0112 | 84 | next | modal | `modal('Return '+id+' to development','QA or UAT rework',notice('Retain the failure evidence in Jira. The corrected revision must pass review and be deployed and retested before it can advance.','amber','alert')+'<label class="form-label" style="margin-top:15px">Defect notes</label><textarea id="defect" class="field full" rows="3" placeholder="Describe the issue">'+esc(t.testNote\|\|'Regression found… (see source/CSV)` |
| UI-0113 | 84 | next | notice | `notice('Retain the failure evidence in Jira. The corrected revision must pass review and be deployed and retested before it can advance.','amber','alert')` |
| UI-0114 | 84 | next | btn | `btn('Cancel','closeModal()')` |
| UI-0115 | 84 | next | btn | `btn('Return to development','rework(\''+id+'\')','primary')` |
| UI-0116 | 84 | next | html-label | `<label class="form-label" style="margin-top:15px">` |
| UI-0117 | 84 | next | html-textarea | `<textarea id="defect" class="field full" rows="3" placeholder="Describe the issue">` |
| UI-0118 | 85 | next | modal | `modal('Dependency check · '+id,'Required feature must be deployed to the next target.',notice(t.dep+' is currently '+st(dep)+'. '+(dep.stage>=4&&!dep.failed?'QA deployment is available.':'This work item cannot advance until the prerequisite is corrected.'),dep.stage>=4&&!dep.failed?'green':'amber','alert'),dep.stage>=4&&!dep.failed?btn('Clear blocker','clearBlock(\''+id+'\')','primary'):btn('Open … (see source/CSV)` |
| UI-0119 | 85 | next | notice | `notice(t.dep+' is currently '+st(dep)+'. '+(dep.stage>=4&&!dep.failed?'QA deployment is available.':'This work item cannot advance until the prerequisite is corrected.'),dep.stage>=4&&!dep.failed?'green':'amber','alert')` |
| UI-0120 | 85 | next | btn | `btn('Clear blocker','clearBlock(\''+id+'\')','primary')` |
| UI-0121 | 85 | next | btn | `btn('Open dependency','closeModal();openTicket(\''+t.dep+'\')','primary')` |
| UI-0122 | 86 | next | modal | `modal('Start development · '+id,'Create the workspace for this Jira issue.', '<div class="form-grid"><div><label class="form-label">Repository</label><input class="field full" readonly value="crm-salesforce"></div><div><label class="form-label">Base branch</label><input class="field full" readonly value="main"></div><div><label class="form-label">Feature branch</label><input class="field full" rea… (see source/CSV)` |
| UI-0123 | 86 | next | check | `check('Jira assignment confirmed')` |
| UI-0124 | 86 | next | check | `check('Branch name linked to Jira issue')` |
| UI-0125 | 86 | next | check | `check('Project dependencies: FFLib and Nebula Logger')` |
| UI-0126 | 86 | next | notice | `notice('Hub will simulate provisioning and transition Jira to In Development.')` |
| UI-0127 | 86 | next | btn | `btn('Cancel','closeModal()')` |
| UI-0128 | 86 | next | btn | `btn('Create workspace','advance(\''+id+'\',1,\'Feature workspace created\',\'GitHub branch and scratch org provisioned; Jira updated\');vscode(\''+id+'\')','primary','branch')` |
| UI-0129 | 86 | next | html-label | `<label class="form-label">` |
| UI-0130 | 86 | next | html-input | `<input class="field full" readonly value="crm-salesforce">` |
| UI-0131 | 86 | next | html-label | `<label class="form-label">` |
| UI-0132 | 86 | next | html-input | `<input class="field full" readonly value="main">` |
| UI-0133 | 86 | next | html-label | `<label class="form-label">` |
| UI-0134 | 86 | next | html-input | `<input class="field full" readonly value="feature/'+id+'">` |
| UI-0135 | 86 | next | html-label | `<label class="form-label">` |
| UI-0136 | 86 | next | html-input | `<input class="field full" readonly value="scratch-'+id.toLowerCase()+'">` |
| UI-0137 | 87 | next | modal | `modal('Submit '+id+' for code review','Simulate finishing work in VS Code and pushing changes to GitHub.', '<div class="external-preview">'+kv('Branch','feature/'+id)+kv('Target branch','qa')+kv('Commit message',id+': '+esc(t.title))+kv('Changed files',t.files.length+' metadata components')+'</div><label class="form-label" style="margin-top:16px">Pull request summary</label><textarea class="field … (see source/CSV)` |
| UI-0138 | 87 | next | kv | `kv('Branch','feature/'+id)` |
| UI-0139 | 87 | next | kv | `kv('Target branch','qa')` |
| UI-0140 | 87 | next | kv | `kv('Commit message',id+': '+esc(t.title))` |
| UI-0141 | 87 | next | kv | `kv('Changed files',t.files.length+' metadata components')` |
| UI-0142 | 87 | next | notice | `notice('The PR will appear in GitHub. Required automated checks and peer review remain separate gates.')` |
| UI-0143 | 87 | next | btn | `btn('Cancel','closeModal()')` |
| UI-0144 | 87 | next | btn | `btn('Create pull request','advance(\''+id+'\',2,\'GitHub pull request opened\',\'Jira moved to In Code Review\')','primary','pr')` |
| UI-0145 | 87 | next | html-label | `<label class="form-label" style="margin-top:16px">` |
| UI-0146 | 87 | next | html-textarea | `<textarea class="field full" rows="3">` |
| UI-0147 | 88 | next | modal | `modal('Review '+id,'GitHub pull request #'+(248+Number(id.split('-')[1])-124),' <div class="between"><h3>Automated checks</h3>'+pill('All passed','green')+'</div>'+['Apex tests · 48/48','Code Analyzer · no blocking issues','Metadata scope verified','Required checks completed'].map(c=>check(c)).join('')+'<h3 style="margin:18px 0 8px">Files changed</h3>'+t.files.map(f=>'<div class="list-check">'+ic(… (see source/CSV)` |
| UI-0148 | 88 | next | pill | `pill('All passed','green')` |
| UI-0149 | 88 | next | check | `check(c)` |
| UI-0150 | 88 | next | btn | `btn('GitHub preview','github(\''+id+'\')')` |
| UI-0151 | 88 | next | btn | `btn('Request changes','advance(\''+id+'\',1,\'Changes requested\',\'Returned to development\')','danger')` |
| UI-0152 | 88 | next | btn | `btn('Approve review','advance(\''+id+'\',3,\'Pull request approved\',\'GitHub reviewer and required checks recorded\')','primary','check')` |
| UI-0153 | 88 | next | html-label | `<label class="form-label" style="margin-top:14px">` |
| UI-0154 | 88 | next | html-textarea | `<textarea class="field full" rows="2" placeholder="Optional review comment">` |
| UI-0155 | 89 | next | modal | `modal(t.qaDeployFailed?'Retry QA deployment':'Merge & deploy to QA','Protected GitHub merge and Salesforce QA deployment',check('Peer review approval')+check('Required CI checks passed')+check('Target: QA partial copy sandbox')+check(t.dep?'Prerequisite '+t.dep+' deployed to QA':'No known unmet dependencies',blocked?'no':'yes')+notice(blocked?'Resolve the prerequisite first.':'Simulated deployment… (see source/CSV)` |
| UI-0156 | 89 | next | check | `check('Peer review approval')` |
| UI-0157 | 89 | next | check | `check('Required CI checks passed')` |
| UI-0158 | 89 | next | check | `check('Target: QA partial copy sandbox')` |
| UI-0159 | 89 | next | check | `check(t.dep?'Prerequisite '+t.dep+' deployed to QA':'No known unmet dependencies',blocked?'no':'yes')` |
| UI-0160 | 89 | next | notice | `notice(blocked?'Resolve the prerequisite first.':'Simulated deployment success will update Jira to Ready for QA. A merge by itself is not a successful promotion.',blocked?'amber':'','info')` |
| UI-0161 | 89 | next | btn | `btn('Cancel','closeModal()')` |
| UI-0162 | 89 | next | disabledBtn | `disabledBtn('Merge & deploy')` |
| UI-0163 | 89 | next | btn | `btn(t.qaDeployFailed?'Retry deployment':'Merge & deploy','qaDeploy(\''+id+'\')','primary','deploy')` |
| UI-0164 | 89 | next | html-label | `<label class="form-label" style="margin-top:15px">` |
| UI-0165 | 89 | next | html-select | `<select class="field full" id="qaOutcome">` |
| UI-0166 | 94 | next | modal | `modal('Verify production · '+id,'Complete the release and close the Jira issue.', ['Post-deployment smoke tests passed','Critical integrations healthy','No new blocking errors in application logs'].map(c=>'<label class="test-checkbox"><input class="check gate" type="checkbox">'+esc(c)+'</label>').join('')+notice('Only mark the Jira issue Done after production verification.','amber','shield'),btn('… (see source/CSV)` |
| UI-0167 | 94 | next | notice | `notice('Only mark the Jira issue Done after production verification.','amber','shield')` |
| UI-0168 | 94 | next | btn | `btn('Cancel','closeModal()')` |
| UI-0169 | 94 | next | btn | `btn('Complete verification','verify(\''+id+'\')','primary','check')` |
| UI-0170 | 94 | next | html-label | `<label class="test-checkbox">` |
| UI-0171 | 94 | next | html-input | `<input class="check gate" type="checkbox">` |
| UI-0172 | 96 | advance | toast | `toast(id+' · '+st(t))` |
| UI-0173 | 99 | qaDeploy | toast | `toast('Deployment failed. Retry from the work item.')` |
| UI-0174 | 100 | testingModal | modal | `modal(env+' testing · '+id,'Record acceptance test evidence for the deployed revision.', '<div class="between"><h3>'+esc(t.title)+'</h3>'+pill(env+' sandbox','blue')+'</div><p class="muted small" style="margin:8px 0 12px">Evaluate the Jira acceptance criteria. All criteria must pass to approve.</p>'+(t.criteria.length?t.criteria:['Verify the implemented behavior matches the agreed requirements.'])… (see source/CSV)` |
| UI-0175 | 100 | testingModal | pill | `pill(env+' sandbox','blue')` |
| UI-0176 | 100 | testingModal | btn | `btn('Cancel','closeModal()')` |
| UI-0177 | 100 | testingModal | btn | `btn('Fail testing','recordTest(\''+id+'\',\''+env+'\',false)','danger')` |
| UI-0178 | 100 | testingModal | btn | `btn('Pass testing','recordTest(\''+id+'\',\''+env+'\',true)','primary','check')` |
| UI-0179 | 100 | testingModal | html-label | `<label class="test-checkbox">` |
| UI-0180 | 100 | testingModal | html-input | `<input class="check gate" type="checkbox">` |
| UI-0181 | 100 | testingModal | html-label | `<label class="form-label" style="margin-top:18px">` |
| UI-0182 | 100 | testingModal | html-textarea | `<textarea class="field full" id="testNote" rows="3" placeholder="Record the result, defects, or evidence links.">` |
| UI-0183 | 101 | recordTest | toast | `toast('Check every acceptance criterion before approving.')` |
| UI-0184 | 101 | recordTest | toast | `toast('Add defect evidence before failing testing.')` |
| UI-0185 | 101 | recordTest | toast | `toast(env+' failure recorded')` |
| UI-0186 | 102 | verify | toast | `toast('Complete all smoke test checks.')` |
| UI-0187 | 103 | pulls | heading | `heading('Pull requests','Review GitHub code changes and required checks without leaving the hub.')` |
| UI-0188 | 103 | pulls | pill | `pill('GitHub · simulated','blue')` |
| UI-0189 | 103 | pulls | pill | `pill('Passed','green')` |
| UI-0190 | 103 | pulls | pill | `pill(t.stage===3?'Approved':'Pending',t.stage===3?'green':'amber')` |
| UI-0191 | 103 | pulls | btn | `btn(t.stage===3?'Deploy to QA':'Review','next(\''+t.id+'\')','primary sm')` |
| UI-0192 | 103 | pulls | btn | `btn('GitHub','github(\''+t.id+'\')','sm','external')` |
| UI-0193 | 103 | pulls | html-table | `<table>` |
| UI-0194 | 103 | pulls | html-th | `<th>` |
| UI-0195 | 103 | pulls | html-th | `<th>` |
| UI-0196 | 103 | pulls | html-th | `<th>` |
| UI-0197 | 103 | pulls | html-th | `<th>` |
| UI-0198 | 103 | pulls | html-th | `<th>` |
| UI-0199 | 104 | testing | heading | `heading('Testing workspace','Functional and business acceptance testing by environment.',btn('Promotion center','go(\'Promotions\')','','promote'))` |
| UI-0200 | 104 | testing | btn | `btn('Promotion center','go(\'Promotions\')','','promote')` |
| UI-0201 | 104 | testing | pill | `pill(env,'blue')` |
| UI-0202 | 104 | testing | pill | `pill(st(t),color(t))` |
| UI-0203 | 104 | testing | btn | `btn('Resolve','next(\''+t.id+'\')','sm')` |
| UI-0204 | 104 | testing | btn | `btn('View item','openTicket(\''+t.id+'\')','sm')` |
| UI-0205 | 104 | testing | btn | `btn('Run tests','testingModal(\''+t.id+'\',\''+env+'\')','primary sm')` |
| UI-0206 | 104 | testing | html-table | `<table>` |
| UI-0207 | 104 | testing | html-th | `<th>` |
| UI-0208 | 104 | testing | html-th | `<th>` |
| UI-0209 | 104 | testing | html-th | `<th>` |
| UI-0210 | 104 | testing | html-th | `<th>` |
| UI-0211 | 106 | selectionTable | pill | `pill(st(t),color(t))` |
| UI-0212 | 106 | selectionTable | html-table | `<table>` |
| UI-0213 | 106 | selectionTable | html-th | `<th style="width:46px">` |
| UI-0214 | 106 | selectionTable | html-th | `<th>` |
| UI-0215 | 106 | selectionTable | html-th | `<th>` |
| UI-0216 | 106 | selectionTable | html-th | `<th>` |
| UI-0217 | 106 | selectionTable | html-input | `<input class="check" aria-label="Select '+t.id+'" type="checkbox" '+(is?'checked':'')+' '+(enabled?'':'disabled')+' onchange="toggleSelection(\''+t.id+'\',\''+kind+'\',this.checked)">` |
| UI-0218 | 109 | scopeSummary | kv | `kv('Selected work items',ids.length)` |
| UI-0219 | 109 | scopeSummary | kv | `kv('Metadata components',files.length)` |
| UI-0220 | 109 | scopeSummary | kv | `kv('Known unmet dependencies',pill(dep.length,dep.length?'red':'green'))` |
| UI-0221 | 109 | scopeSummary | pill | `pill(dep.length,dep.length?'red':'green')` |
| UI-0222 | 109 | scopeSummary | kv | `kv('Target',target===6?'UAT':'Production')` |
| UI-0223 | 109 | scopeSummary | notice | `notice(dep.map(esc).join('<br>'),'amber','alert')` |
| UI-0224 | 112 | promotions | pill | `pill('QA to UAT','blue')` |
| UI-0225 | 112 | promotions | notice | `notice('Excluded QA changes stay in QA. This prototype uses a selective, commit-based promotion strategy.','')` |
| UI-0226 | 112 | promotions | btn | `btn('Prepare promotion','preparePromotion()','primary','promote')` |
| UI-0227 | 112 | promotions | disabledBtn | `disabledBtn('Prepare promotion')` |
| UI-0228 | 113 | promotions | pill | `pill('Ready','green')` |
| UI-0229 | 113 | promotions | check | `check(c)` |
| UI-0230 | 113 | promotions | notice | `notice('Shared permission-set metadata detected. Simulated review preserves existing UAT additions and adds the incoming fields.','amber','alert')` |
| UI-0231 | 113 | promotions | kv | `kv('Branch','<span class="mono">promotion/uat/'+p.id+'</span>')` |
| UI-0232 | 113 | promotions | kv | `kv('Target','uat')` |
| UI-0233 | 113 | promotions | kv | `kv('PR','#312')` |
| UI-0234 | 113 | promotions | btn | `btn('Cancel promotion','cancelPromotion()')` |
| UI-0235 | 113 | promotions | btn | `btn('Create PR & run validation','validatePromotion()','primary','pr')` |
| UI-0236 | 113 | promotions | html-label | `<label class="test-checkbox">` |
| UI-0237 | 113 | promotions | html-input | `<input type="checkbox" id="scopeCheck" class="check">` |
| UI-0238 | 114 | promotions | pill | `pill('Passed','green')` |
| UI-0239 | 114 | promotions | check | `check(c)` |
| UI-0240 | 114 | promotions | notice | `notice('The hub respects GitHub required reviewers and protected branch rules. This example simulates an authorized approval.','','shield')` |
| UI-0241 | 114 | promotions | btn | `btn('GitHub PR preview','promotionGit()','','external')` |
| UI-0242 | 114 | promotions | btn | `btn('Approve, merge & deploy','mergePromotion()','primary','deploy')` |
| UI-0243 | 114 | promotions | html-label | `<label class="test-checkbox">` |
| UI-0244 | 114 | promotions | html-input | `<input type="checkbox" id="promotionApproval" class="check">` |
| UI-0245 | 114 | promotions | html-label | `<label class="form-label" style="margin-top:15px">` |
| UI-0246 | 114 | promotions | html-select | `<select class="field full" id="promoOutcome">` |
| UI-0247 | 115 | promotions | notice | `notice('PR #312 is merged, but UAT deployment failed. Jira remains at QA Passed; the target environment is not marked promoted.','red','alert')` |
| UI-0248 | 115 | promotions | check | `check('GitHub merge completed')` |
| UI-0249 | 115 | promotions | check | `check('Salesforce metadata deployment failed','no')` |
| UI-0250 | 115 | promotions | check | `check('Jira Ready for UAT transition pending','wait')` |
| UI-0251 | 115 | promotions | btn | `btn('Retry deployment (simulate success)','finishPromotion()','primary','refresh')` |
| UI-0252 | 116 | promotions | pill | `pill('Succeeded','green')` |
| UI-0253 | 116 | promotions | notice | `notice('Only '+ids.join(', ')+' '+(ids.length===1?'was':'were')+' promoted. Other QA work was not included.','green','checkcircle')` |
| UI-0254 | 116 | promotions | check | `check(c)` |
| UI-0255 | 116 | promotions | kv | `kv('Deployment',esc(p.deployment\|\|'DEP-0087'))` |
| UI-0256 | 116 | promotions | btn | `btn('Start new promotion','resetPromotion()')` |
| UI-0257 | 116 | promotions | btn | `btn('Open UAT testing','go(\'Testing\')','primary','test')` |
| UI-0258 | 117 | promotions | heading | `heading(title,'Promote selected work from QA to UAT through a protected GitHub workflow.',p&&current!==4?pill(current===3?'Deployment failed':'In progress',current===3?'red':'blue'):'')` |
| UI-0259 | 117 | promotions | pill | `pill(current===3?'Deployment failed':'In progress',current===3?'red':'blue')` |
| UI-0260 | 118 | preparePromotion | toast | `toast('Choose eligible tickets and satisfy dependencies.')` |
| UI-0261 | 119 | cancelPromotion | toast | `toast('Draft promotion cancelled')` |
| UI-0262 | 121 | validatePromotion | toast | `toast('Review and confirm the promotion scope.')` |
| UI-0263 | 122 | promotionGit | modal | `modal('GitHub · PR #312','Simulated promotion PR','<div class="external-preview"><h3>Promote '+s.promotion.ids.join(', ')+' to UAT</h3>'+kv('Source','promotion/uat/'+s.promotion.id)+kv('Target','uat')+kv('Checks',pill('Passed','green'))+'</div>'+notice('Native GitHub remains the fallback for review, merge and conflict resolution.'))` |
| UI-0264 | 122 | promotionGit | kv | `kv('Source','promotion/uat/'+s.promotion.id)` |
| UI-0265 | 122 | promotionGit | kv | `kv('Target','uat')` |
| UI-0266 | 122 | promotionGit | kv | `kv('Checks',pill('Passed','green'))` |
| UI-0267 | 122 | promotionGit | pill | `pill('Passed','green')` |
| UI-0268 | 122 | promotionGit | notice | `notice('Native GitHub remains the fallback for review, merge and conflict resolution.')` |
| UI-0269 | 123 | mergePromotion | toast | `toast('Approval is required before merge.')` |
| UI-0270 | 123 | mergePromotion | toast | `toast('Selected revisions or approvals changed; re-prepare promotion.')` |
| UI-0271 | 124 | finishPromotion | toast | `toast('Scope is no longer eligible. Revalidate before retry.')` |
| UI-0272 | 124 | finishPromotion | toast | `toast('UAT promotion completed')` |
| UI-0273 | 127 | releases | pill | `pill('Draft','blue')` |
| UI-0274 | 127 | releases | notice | `notice('Not all UAT work must ship. Only the selected ticket revisions will be included in the production release.')` |
| UI-0275 | 127 | releases | btn | `btn('Create version & release','newRelease()','primary','release')` |
| UI-0276 | 127 | releases | disabledBtn | `disabledBtn('Create version & release')` |
| UI-0277 | 127 | releases | html-label | `<label class="form-label">` |
| UI-0278 | 127 | releases | html-input | `<input id="releaseVersion" class="field full" value="'+esc(releaseVersion)+'" oninput="releaseVersion=this.value">` |
| UI-0279 | 127 | releases | html-label | `<label class="form-label">` |
| UI-0280 | 127 | releases | html-input | `<input class="field full" value="'+esc(releaseName)+'" oninput="releaseName=this.value">` |
| UI-0281 | 128 | releases | pill | `pill('Jira version created','green')` |
| UI-0282 | 128 | releases | kv | `kv('Version',esc(r.version))` |
| UI-0283 | 128 | releases | kv | `kv('Release name',esc(r.name))` |
| UI-0284 | 128 | releases | kv | `kv('Target branch','main')` |
| UI-0285 | 128 | releases | kv | `kv('Promotion branch','<span class="mono">release/'+esc(r.version)+'</span>')` |
| UI-0286 | 128 | releases | check | `check(c)` |
| UI-0287 | 128 | releases | btn | `btn('Cancel draft','cancelRelease()')` |
| UI-0288 | 128 | releases | btn | `btn('Prepare PR & validate production','validateRelease()','primary','shield')` |
| UI-0289 | 128 | releases | html-label | `<label class="test-checkbox">` |
| UI-0290 | 128 | releases | html-input | `<input class="check" id="rollbackPlan" type="checkbox">` |
| UI-0291 | 129 | releases | pill | `pill('Passed','green')` |
| UI-0292 | 129 | releases | check | `check(c)` |
| UI-0293 | 129 | releases | notice | `notice('Validation is bound to the selected scope and target baseline. Production deployment requires explicit release manager approval.','','shield')` |
| UI-0294 | 129 | releases | btn | `btn('GitHub PR preview','releaseGit()','','external')` |
| UI-0295 | 129 | releases | btn | `btn('Approve production release','approveRelease()','primary','check')` |
| UI-0296 | 129 | releases | html-label | `<label class="test-checkbox">` |
| UI-0297 | 129 | releases | html-input | `<input class="check" id="releaseApprove" type="checkbox">` |
| UI-0298 | 130 | releases | pill | `pill('Approved','green')` |
| UI-0299 | 130 | releases | notice | `notice('Production is a protected environment. This action simulates a release deployment and reconciliation of the production branch.','amber','shield')` |
| UI-0300 | 130 | releases | kv | `kv('Release',esc(r.version))` |
| UI-0301 | 130 | releases | kv | `kv('Environment','Production')` |
| UI-0302 | 130 | releases | kv | `kv('Approvals','Release Manager · approved')` |
| UI-0303 | 130 | releases | kv | `kv('GitHub PR','#340')` |
| UI-0304 | 130 | releases | btn | `btn('Execute release','executeRelease()','primary','deploy')` |
| UI-0305 | 130 | releases | html-label | `<label class="form-label" style="margin-top:15px">` |
| UI-0306 | 130 | releases | html-select | `<select id="releaseOutcome" class="field full">` |
| UI-0307 | 130 | releases | html-label | `<label class="test-checkbox">` |
| UI-0308 | 130 | releases | html-input | `<input class="check" id="prodConfirm" type="checkbox">` |
| UI-0309 | 131 | releases | notice | `notice('Do not close Jira tickets or mark the Jira version released. Review deployment evidence, reconcile the target branch and retry only after approval.','red','alert')` |
| UI-0310 | 131 | releases | check | `check('Approved release scope captured')` |
| UI-0311 | 131 | releases | check | `check('Production deployment failed','no')` |
| UI-0312 | 131 | releases | check | `check('Jira version release pending','wait')` |
| UI-0313 | 131 | releases | btn | `btn('Retry approved deployment','retryRelease()','primary','refresh')` |
| UI-0314 | 132 | releases | pill | `pill(done?'Complete':'Awaiting verification','green')` |
| UI-0315 | 132 | releases | notice | `notice(esc(r.version)+' deployed successfully to production. Jira version '+(done?'and issues are closed.':'is marked released; complete post-release verification.'),'green','checkcircle')` |
| UI-0316 | 132 | releases | check | `check(c)` |
| UI-0317 | 132 | releases | check | `check('Post-release verification',done?'yes':'wait')` |
| UI-0318 | 132 | releases | kv | `kv('Deployment',esc(r.deployment\|\|'DEP-0090'))` |
| UI-0319 | 132 | releases | pill | `pill('Done','green')` |
| UI-0320 | 132 | releases | btn | `btn('Verify','openTicket(\''+id+'\');next(\''+id+'\')','primary sm','check')` |
| UI-0321 | 132 | releases | btn | `btn('Plan another release','resetRelease()')` |
| UI-0322 | 132 | releases | btn | `btn('View dashboard','go(\'Dashboard\')','primary','dashboard')` |
| UI-0323 | 133 | releases | heading | `heading(r?esc(r.version)+' · '+esc(r.name):'Release planning','Create Jira versions, validate selected scope and coordinate protected production releases.',r?pill(current>=5?'Released':current===4?'Failed':'In preparation',current>=5?'green':current===4?'red':'blue'):'')` |
| UI-0324 | 133 | releases | pill | `pill(current>=5?'Released':current===4?'Failed':'In preparation',current>=5?'green':current===4?'red':'blue')` |
| UI-0325 | 134 | newRelease | toast | `toast('Choose eligible items and satisfy dependencies.')` |
| UI-0326 | 134 | newRelease | toast | `toast('Enter a version and release name.')` |
| UI-0327 | 137 | validateRelease | toast | `toast('Review the rollback plan first.')` |
| UI-0328 | 138 | releaseGit | modal | `modal('GitHub · PR #340','Simulated production release PR','<div class="external-preview"><h3>Release '+esc(s.release.version)+'</h3>'+kv('Source',esc('release/'+s.release.version))+kv('Target','main')+kv('Checks',pill('Passed','green'))+'</div>'+notice('Native GitHub and protected branch controls remain authoritative.'))` |
| UI-0329 | 138 | releaseGit | kv | `kv('Source',esc('release/'+s.release.version))` |
| UI-0330 | 138 | releaseGit | kv | `kv('Target','main')` |
| UI-0331 | 138 | releaseGit | kv | `kv('Checks',pill('Passed','green'))` |
| UI-0332 | 138 | releaseGit | pill | `pill('Passed','green')` |
| UI-0333 | 138 | releaseGit | notice | `notice('Native GitHub and protected branch controls remain authoritative.')` |
| UI-0334 | 139 | approveRelease | toast | `toast('Explicit release approval required.')` |
| UI-0335 | 140 | executeRelease | toast | `toast('Confirm the production deployment.')` |
| UI-0336 | 140 | executeRelease | toast | `toast('Release scope changed. Revalidate before proceeding.')` |
| UI-0337 | 141 | retryRelease | modal | `modal('Retry production deployment','Simulated authorized recovery',notice('Previous failed attempt remains in deployment history. Confirm the production baseline and approval are still valid.','amber','alert')+'<label class="test-checkbox"><input class="check" id="retryCheck" type="checkbox">Confirm baseline and approval revalidated.</label>',btn('Cancel','closeModal()')+btn('Retry release','if(d… (see source/CSV)` |
| UI-0338 | 141 | retryRelease | notice | `notice('Previous failed attempt remains in deployment history. Confirm the production baseline and approval are still valid.','amber','alert')` |
| UI-0339 | 141 | retryRelease | btn | `btn('Cancel','closeModal()')` |
| UI-0340 | 141 | retryRelease | btn | `btn('Retry release','if(document.getElementById(\'retryCheck\').checked){closeModal();finishRelease()}else toast(\'Confirm revalidation first.\')','primary')` |
| UI-0341 | 141 | retryRelease | toast | `toast(\'Confirm revalidation first.\')','primary')` |
| UI-0342 | 141 | retryRelease | html-label | `<label class="test-checkbox">` |
| UI-0343 | 141 | retryRelease | html-input | `<input class="check" id="retryCheck" type="checkbox">` |
| UI-0344 | 142 | finishRelease | toast | `toast('Release no longer eligible.')` |
| UI-0345 | 142 | finishRelease | toast | `toast('Production release deployed (simulated)')` |
| UI-0346 | 143 | deploymentTable | pill | `pill(d.env,d.env==='Production'?'purple':'neutral')` |
| UI-0347 | 143 | deploymentTable | pill | `pill(d.result,d.result==='Succeeded'?'green':'red')` |
| UI-0348 | 143 | deploymentTable | html-table | `<table>` |
| UI-0349 | 143 | deploymentTable | html-th | `<th>` |
| UI-0350 | 143 | deploymentTable | html-th | `<th>` |
| UI-0351 | 143 | deploymentTable | html-th | `<th>` |
| UI-0352 | 143 | deploymentTable | html-th | `<th>` |
| UI-0353 | 144 | deployments | heading | `heading('Deployments','Track actual environment deployment evidence, not just Git merges.')` |
| UI-0354 | 144 | deployments | pill | `pill('Simulation','blue')` |
| UI-0355 | 145 | deploymentDetail | modal | `modal('Deployment '+d.id, d.env+' · simulated GitHub Actions run',kv('Status',pill(d.result,d.result==='Succeeded'?'green':'red'))+kv('Revision',esc(d.rev))+kv('Scope',esc(d.scope.join(', ')))+kv('Timestamp',esc(d.time))+ '<div style="margin-top:16px">'+['Prepare approved metadata manifest','Validate target baseline','Execute Salesforce metadata deployment','Verify environment state'].map((v,i)=>c… (see source/CSV)` |
| UI-0356 | 145 | deploymentDetail | kv | `kv('Status',pill(d.result,d.result==='Succeeded'?'green':'red'))` |
| UI-0357 | 145 | deploymentDetail | pill | `pill(d.result,d.result==='Succeeded'?'green':'red')` |
| UI-0358 | 145 | deploymentDetail | kv | `kv('Revision',esc(d.rev))` |
| UI-0359 | 145 | deploymentDetail | kv | `kv('Scope',esc(d.scope.join(', ')))` |
| UI-0360 | 145 | deploymentDetail | kv | `kv('Timestamp',esc(d.time))` |
| UI-0361 | 145 | deploymentDetail | check | `check(v,d.result==='Succeeded'\|\|i<2?'yes':i===2?'no':'wait')` |
| UI-0362 | 146 | matrix | heading | `heading('Environment matrix','See where every work item is actually deployed, independent of Jira status.')` |
| UI-0363 | 146 | matrix | pill | `pill(st(t),color(t))` |
| UI-0364 | 146 | matrix | notice | `notice('The real product will reconcile deployment artifacts and target org state, including drift and revisions. This prototype models the latest approved workflow state, not actual metadata inventory.')` |
| UI-0365 | 146 | matrix | html-table | `<table>` |
| UI-0366 | 146 | matrix | html-th | `<th>` |
| UI-0367 | 146 | matrix | html-th | `<th style="text-align:center">` |
| UI-0368 | 146 | matrix | html-th | `<th style="text-align:center">` |
| UI-0369 | 146 | matrix | html-th | `<th style="text-align:center">` |
| UI-0370 | 146 | matrix | html-th | `<th style="text-align:center">` |
| UI-0371 | 146 | matrix | html-th | `<th>` |
| UI-0372 | 147 | activity | heading | `heading('Activity & audit trail','A unified timeline of Jira, GitHub, approval and Salesforce deployment events.')` |
| UI-0373 | 147 | activity | pill | `pill(s.activity.length+' events','blue')` |
| UI-0374 | 148 | integrations | heading | `heading('Integrations','Native systems remain independently usable. All connections here are simulated.')` |
| UI-0375 | 148 | integrations | pill | `pill('Demo only','blue')` |
| UI-0376 | 148 | integrations | pill | `pill('Simulated','green')` |
| UI-0377 | 148 | integrations | btn | `btn('Inspect','integrationDetail(\''+n+'\')','sm')` |
| UI-0378 | 149 | integrationDetail | modal | `modal(n+' connection','Demo only',notice('No credentials or live connections have been configured. The hub simulates events and updates locally.')+kv('Source of truth',n)+kv('Sync mode','Simulated event and reconciliation flow')+kv('Authentication','Not configured'))` |
| UI-0379 | 149 | integrationDetail | notice | `notice('No credentials or live connections have been configured. The hub simulates events and updates locally.')` |
| UI-0380 | 149 | integrationDetail | kv | `kv('Source of truth',n)` |
| UI-0381 | 149 | integrationDetail | kv | `kv('Sync mode','Simulated event and reconciliation flow')` |
| UI-0382 | 149 | integrationDetail | kv | `kv('Authentication','Not configured')` |
| UI-0383 | 150 | settings | heading | `heading('Project settings','Proposed default Salesforce delivery workflow for CRM Delivery.')` |
| UI-0384 | 150 | settings | check | `check(x)` |
| UI-0385 | 150 | settings | btn | `btn('Demo scenarios','scenarioModal()','primary','settings')` |
| UI-0386 | 151 | scenarioModal | modal | `modal('Demo scenarios','Choose a starting point for the guided workflow. Changes replace your simulated progress.', '<div class="stack"><div class="card card-pad"><div class="between"><div><h3>Full journey</h3><p class="muted small">Start at Jira assignment with SF-124. Develop, review and release.</p></div>'+btn('Load','loadScenario(\'start\')','primary sm')+'</div></div><div class="card card-pad… (see source/CSV)` |
| UI-0387 | 151 | scenarioModal | btn | `btn('Load','loadScenario(\'start\')','primary sm')` |
| UI-0388 | 151 | scenarioModal | btn | `btn('Load','loadScenario(\'qa\')','primary sm')` |
| UI-0389 | 151 | scenarioModal | btn | `btn('Load','loadScenario(\'release\')','primary sm')` |
| UI-0390 | 152 | loadScenario | toast | `toast('Demo scenario loaded')` |
| UI-0391 | 153 | searchModal | modal | `modal('Search work items','Find by Jira key, title or assignee.','<input class="field full" placeholder="Search Jira work items…" id="searchBox" oninput="searchResults(this.value)"><div id="searchResults" style="margin-top:14px"></div>')` |
| UI-0392 | 153 | searchModal | html-input | `<input class="field full" placeholder="Search Jira work items…" id="searchBox" oninput="searchResults(this.value)">` |
| UI-0393 | 154 | searchResults | pill | `pill('Backlog','blue')` |
| UI-0394 | 154 | searchResults | btn | `btn('Open',t.isBacklog?'closeModal();backlogDetail(\''+t.id+'\')':'closeModal();openTicket(\''+t.id+'\')','sm')` |
| UI-0395 | 158 | readinessPill | pill | `pill(t.readiness==='Ready'?'Ready to pull':t.readiness,t.readiness==='Ready'?'green':t.readiness==='Blocked'?'red':'amber')` |
| UI-0396 | 158 | readinessPill | state-definition | `function readinessPill(t){return pill(t.readiness==='Ready'?'Ready to pull':t.readiness,t.readiness==='Ready'?'green':t.readiness==='Blocked'?'red':'amber')}` |
| UI-0397 | 159 | backlogPreview | btn | `btn('View backlog','go(\'Backlog\')','sm','backlog')` |
| UI-0398 | 159 | backlogPreview | pill | `pill(t.priority,t.priority==='High'?'amber':'neutral')` |
| UI-0399 | 159 | backlogPreview | btn | `btn('Pull','claimBacklogModal(\''+t.id+'\')','sm','plus')` |
| UI-0400 | 160 | backlogPage | heading | `heading('Product backlog','Browse unassigned Jira work, create new tickets and pull ready work into your current sprint.',btn('My work','go(\'My Work\')','','ticket')+btn('Create Jira ticket','openCreateIssue()','primary','plus'))` |
| UI-0401 | 160 | backlogPage | btn | `btn('My work','go(\'My Work\')','','ticket')` |
| UI-0402 | 160 | backlogPage | btn | `btn('Create Jira ticket','openCreateIssue()','primary','plus')` |
| UI-0403 | 160 | backlogPage | pill | `pill('Jira · simulated','blue')` |
| UI-0404 | 160 | backlogPage | notice | `notice('Pulling a ticket assigns it to your connected Jira identity and moves it into your current work. Tickets that need refinement or have a blocker cannot be pulled. No live Jira changes occur in this prototype.','','info')` |
| UI-0405 | 160 | backlogPage | html-input | `<input aria-label="Search backlog" class="field filter-input" placeholder="Search backlog…" value="'+esc(backlogFilter)+'" oninput="backlogFilter=this.value;renderBacklogRows()">` |
| UI-0406 | 160 | backlogPage | html-select | `<select aria-label="Priority" class="field" onchange="backlogPriority=this.value;renderBacklogRows()">` |
| UI-0407 | 160 | backlogPage | html-select | `<select aria-label="Readiness" class="field" onchange="backlogReadiness=this.value;renderBacklogRows()">` |
| UI-0408 | 161 | backlogRows | pill | `pill(t.priority,t.priority==='High'?'amber':'neutral')` |
| UI-0409 | 161 | backlogRows | btn | `btn('Pull into My Work','claimBacklogModal(\''+t.id+'\')','primary sm','plus')` |
| UI-0410 | 161 | backlogRows | btn | `btn('View details','backlogDetail(\''+t.id+'\')','sm')` |
| UI-0411 | 161 | backlogRows | html-table | `<table>` |
| UI-0412 | 161 | backlogRows | html-th | `<th>` |
| UI-0413 | 161 | backlogRows | html-th | `<th>` |
| UI-0414 | 161 | backlogRows | html-th | `<th>` |
| UI-0415 | 161 | backlogRows | html-th | `<th>` |
| UI-0416 | 161 | backlogRows | html-th | `<th>` |
| UI-0417 | 161 | backlogRows | html-th | `<th>` |
| UI-0418 | 161 | backlogRows | html-th | `<th>` |
| UI-0419 | 161 | backlogRows | html-button | `<button class="backlog-ticket" onclick="backlogDetail(\''+t.id+'\')">` |
| UI-0420 | 163 | backlogDetail | modal | `modal(id+' · '+t.title,'Jira backlog · CRM Delivery','<div class="between wrap"><div class="row wrap">'+pill(t.type,'blue')+pill(t.priority,t.priority==='High'?'amber':'neutral')+readinessPill(t)+'</div><span class="muted small">'+(t.points===null?'Unestimated':t.points+' story points')+'</span></div><div style="margin:18px 0"><h3>Description</h3><p class="body-text" style="margin-top:8px;white-sp… (see source/CSV)` |
| UI-0421 | 163 | backlogDetail | pill | `pill(t.type,'blue')` |
| UI-0422 | 163 | backlogDetail | pill | `pill(t.priority,t.priority==='High'?'amber':'neutral')` |
| UI-0423 | 163 | backlogDetail | check | `check(esc(c),'wait')` |
| UI-0424 | 163 | backlogDetail | kv | `kv('Epic',esc(t.epic\|\|'None'))` |
| UI-0425 | 163 | backlogDetail | kv | `kv('Reporter',esc(t.reporter\|\|'Not recorded'))` |
| UI-0426 | 163 | backlogDetail | kv | `kv('Labels',esc((t.labels\|\|[]).join(', ')\|\|'None'))` |
| UI-0427 | 163 | backlogDetail | kv | `kv('Assignee','Unassigned')` |
| UI-0428 | 163 | backlogDetail | kv | `kv('Dependency',t.dep?esc(t.dep):'None')` |
| UI-0429 | 163 | backlogDetail | notice | `notice(t.readiness==='Blocked'?'The prerequisite '+t.dep+' must be resolved before this item can be pulled.':'This item still needs product-owner refinement and approved acceptance criteria.','amber','alert')` |
| UI-0430 | 163 | backlogDetail | notice | `notice('This ticket is ready for development. Pull it into your current sprint when you have capacity.','green','checkcircle')` |
| UI-0431 | 163 | backlogDetail | btn | `btn('Close','closeModal()')` |
| UI-0432 | 163 | backlogDetail | btn | `btn('Pull into My Work','claimBacklogModal(\''+id+'\')','primary','plus')` |
| UI-0433 | 163 | backlogDetail | btn | `btn('Mark ready','markReadyModal(\''+id+'\')','primary','check')` |
| UI-0434 | 163 | backlogDetail | html-button | `<button class="btn primary" disabled>` |
| UI-0435 | 164 | claimBacklogModal | toast | `toast('This ticket is no longer available to pull.')` |
| UI-0436 | 164 | claimBacklogModal | modal | `modal('Pull '+id+' into My Work','Self-assign this ready Jira work item.','<div class="external-preview"><h3>'+esc(t.title)+'</h3>'+kv('Current assignee','Unassigned')+kv('New assignee','<div class="row"><span class="avatar">AB</span>Austin Barthel</div>')+kv('Target sprint','Sprint 24')+kv('Story points',t.points===null?'Unestimated':t.points)+kv('My active tickets after pull',active+1)+kv('Jira … (see source/CSV)` |
| UI-0437 | 164 | claimBacklogModal | kv | `kv('Current assignee','Unassigned')` |
| UI-0438 | 164 | claimBacklogModal | kv | `kv('New assignee','<div class="row"><span class="avatar">AB</span>Austin Barthel</div>')` |
| UI-0439 | 164 | claimBacklogModal | kv | `kv('Target sprint','Sprint 24')` |
| UI-0440 | 164 | claimBacklogModal | kv | `kv('Story points',t.points===null?'Unestimated':t.points)` |
| UI-0441 | 164 | claimBacklogModal | kv | `kv('My active tickets after pull',active+1)` |
| UI-0442 | 164 | claimBacklogModal | kv | `kv('Jira status',pill('Assigned','blue'))` |
| UI-0443 | 164 | claimBacklogModal | pill | `pill('Assigned','blue')` |
| UI-0444 | 164 | claimBacklogModal | notice | `notice('The ticket will leave the backlog and appear in My Work. Branch and scratch-org creation stay separate until you start development.')` |
| UI-0445 | 164 | claimBacklogModal | btn | `btn('Cancel','closeModal()')` |
| UI-0446 | 164 | claimBacklogModal | btn | `btn('Confirm & pull ticket','claimBacklog(\''+id+'\')','primary','plus')` |
| UI-0447 | 165 | claimBacklog | toast | `toast('Ticket unavailable or already assigned. Refresh the backlog.')` |
| UI-0448 | 165 | claimBacklog | toast | `toast(id+' assigned to you. Ready to start development.')` |
| UI-0449 | 166 | returnBacklogModal | modal | `modal('Return '+id+' to backlog','Release an unstarted assignment.',notice('This unstarted ticket will be unassigned and made available to the team again. Its Jira details and acceptance criteria will be retained.','amber','info'),btn('Cancel','closeModal()')+btn('Return to backlog','returnBacklog(\''+id+'\')','primary','refresh'))` |
| UI-0450 | 166 | returnBacklogModal | notice | `notice('This unstarted ticket will be unassigned and made available to the team again. Its Jira details and acceptance criteria will be retained.','amber','info')` |
| UI-0451 | 166 | returnBacklogModal | btn | `btn('Cancel','closeModal()')` |
| UI-0452 | 166 | returnBacklogModal | btn | `btn('Return to backlog','returnBacklog(\''+id+'\')','primary','refresh')` |
| UI-0453 | 167 | returnBacklog | toast | `toast('Only unstarted tickets pulled from backlog can be returned.')` |
| UI-0454 | 167 | returnBacklog | toast | `toast(id+' returned to backlog')` |
| UI-0455 | 174 | jiraSettingsCard | pill | `pill('Jira · simulated','blue')` |
| UI-0456 | 174 | jiraSettingsCard | pill | `pill(p.enabled?'Enabled':'Disabled',p.enabled?'green':'neutral')` |
| UI-0457 | 174 | jiraSettingsCard | pill | `pill('Always required','blue')` |
| UI-0458 | 174 | jiraSettingsCard | btn | `btn('Discard changes','discardJiraSettings()')` |
| UI-0459 | 174 | jiraSettingsCard | btn | `btn('Save Jira settings','saveJiraSettings()','primary','check')` |
| UI-0460 | 174 | jiraSettingsCard | html-label | `<label class="form-label">` |
| UI-0461 | 174 | jiraSettingsCard | html-input | `<input class="field full" value="CRM Delivery (SF)" readonly>` |
| UI-0462 | 174 | jiraSettingsCard | html-label | `<label class="form-label" for="defaultIssueType">` |
| UI-0463 | 174 | jiraSettingsCard | html-select | `<select id="defaultIssueType" class="field full" onchange="jiraDraft.defaultType=this.value">` |
| UI-0464 | 174 | jiraSettingsCard | html-label | `<label class="jira-type-option '+(jiraDraft.profiles[t].enabled?'enabled':'')+'">` |
| UI-0465 | 174 | jiraSettingsCard | html-input | `<input class="check" type="checkbox" '+(jiraDraft.profiles[t].enabled?'checked':'')+' onchange="toggleJiraType(\''+t+'\',this.checked)">` |
| UI-0466 | 174 | jiraSettingsCard | html-button | `<button class="btn '+(t===profileType?'primary':'')+'" onclick="selectJiraProfile(\''+t+'\')">` |
| UI-0467 | 174 | jiraSettingsCard | html-label | `<label class="form-label" for="jiraPriority">` |
| UI-0468 | 174 | jiraSettingsCard | html-select | `<select id="jiraPriority" class="field full" onchange="jiraDraft.profiles[profileType].priority=this.value">` |
| UI-0469 | 174 | jiraSettingsCard | html-label | `<label class="form-label" for="jiraStartStatus">` |
| UI-0470 | 174 | jiraSettingsCard | html-select | `<select id="jiraStartStatus" class="field full" onchange="jiraDraft.profiles[profileType].readiness=this.value">` |
| UI-0471 | 174 | jiraSettingsCard | html-label | `<label class="form-label" for="jiraTemplate">` |
| UI-0472 | 174 | jiraSettingsCard | html-textarea | `<textarea id="jiraTemplate" class="field full" rows="3" placeholder="Enter a suggested structure for new '+esc(profileType.toLowerCase())+' tickets…" oninput="jiraDraft.profiles[profileType].template=this.value">` |
| UI-0473 | 174 | jiraSettingsCard | html-select | `<select aria-label="'+esc(f.label)+' field rule" class="field jira-mode-select" onchange="jiraDraft.profiles[profileType].fields[\''+f.key+'\']=this.value">` |
| UI-0474 | 177 | toggleJiraType | toast | `toast('At least one issue type must remain enabled.')` |
| UI-0475 | 178 | discardJiraSettings | toast | `toast('Unsaved Jira settings discarded')` |
| UI-0476 | 179 | saveJiraSettings | toast | `toast('Select an enabled default issue type.')` |
| UI-0477 | 179 | saveJiraSettings | toast | `toast('Jira creation settings saved')` |
| UI-0478 | 184 | issueInput | html-textarea | `<textarea class="field full" '+attrs+' rows="'+(f.key==='description'?4:3)+'" placeholder="'+esc(f.hint)+'">` |
| UI-0479 | 184 | issueInput | html-select | `<select class="field full" '+attrs+' onchange="setIssueVal(\''+f.key+'\',this.value)">` |
| UI-0480 | 184 | issueInput | html-select | `<select class="field full" '+attrs+' onchange="setIssueVal(\''+f.key+'\',this.value)">` |
| UI-0481 | 184 | issueInput | html-input | `<input class="field full" '+attrs+' type="'+(f.kind==='number'?'number':'text')+'" '+(f.kind==='number'?'min="0" step="any"':'')+' value="'+esc(v)+'" placeholder="'+esc(f.hint)+'">` |
| UI-0482 | 184 | issueInput | html-label | `<label class="form-label" for="issue-'+f.key+'">` |
| UI-0483 | 185 | renderIssueForm | pill | `pill(p.readiness==='Ready'?'Ready to pull':'Needs refinement',p.readiness==='Ready'?'green':'amber')` |
| UI-0484 | 185 | renderIssueForm | notice | `notice(esc(issueError),'red','alert')` |
| UI-0485 | 185 | renderIssueForm | html-label | `<label class="form-label" for="newIssueType">` |
| UI-0486 | 185 | renderIssueForm | html-select | `<select id="newIssueType" class="field full" onchange="changeIssueType(this.value)">` |
| UI-0487 | 185 | renderIssueForm | html-label | `<label class="form-label" for="issue-summary">` |
| UI-0488 | 185 | renderIssueForm | html-input | `<input id="issue-summary" class="field full" maxlength="255" aria-required="true" value="'+esc(v.summary\|\|'')+'" placeholder="Briefly describe the work" oninput="setIssueVal(\'summary\',this.value)">` |
| UI-0489 | 186 | renderIssueForm | modal | `modal('Create Jira ticket','New work item · simulated Jira integration',body,btn('Cancel','closeModal()')+btn('Create ticket','createJiraIssue()','primary','plus'))` |
| UI-0490 | 186 | renderIssueForm | btn | `btn('Cancel','closeModal()')` |
| UI-0491 | 186 | renderIssueForm | btn | `btn('Create ticket','createJiraIssue()','primary','plus')` |
| UI-0492 | 202 | createJiraIssue | toast | `toast(id+' created in the backlog (simulated)')` |
| UI-0493 | 204 | showIssueError | notice | `notice(esc(message),'red','alert')` |
| UI-0494 | 204 | showIssueError | toast | `toast(message)` |
| UI-0495 | 206 | markReadyModal | modal | `modal('Mark '+id+' ready','Simulate a product-owner refinement decision.',notice('Confirm this issue is sufficiently refined and the acceptance criteria are understood. Changing it to Ready will enable developers to pull it into My Work.','amber','info')+'<label class="test-checkbox" style="margin-top:10px"><input class="check" id="refinementConfirmed" type="checkbox">Refinement and acceptance cri… (see source/CSV)` |
| UI-0496 | 206 | markReadyModal | notice | `notice('Confirm this issue is sufficiently refined and the acceptance criteria are understood. Changing it to Ready will enable developers to pull it into My Work.','amber','info')` |
| UI-0497 | 206 | markReadyModal | btn | `btn('Cancel','closeModal()')` |
| UI-0498 | 206 | markReadyModal | btn | `btn('Confirm ready','markBacklogReady(\''+id+'\')','primary','check')` |
| UI-0499 | 206 | markReadyModal | html-label | `<label class="test-checkbox" style="margin-top:10px">` |
| UI-0500 | 206 | markReadyModal | html-input | `<input class="check" id="refinementConfirmed" type="checkbox">` |
| UI-0501 | 207 | markBacklogReady | toast | `toast('Confirm refinement before marking ready.')` |
| UI-0502 | 207 | markBacklogReady | toast | `toast(id+' is ready to pull')` |
