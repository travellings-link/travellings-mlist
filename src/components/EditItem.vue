<script setup>
import { ref, onMounted, onUnmounted, watch, computed } from 'vue';
import { useToast } from 'vue-toastification';
import { useI18n } from 'vue-i18n';
import { tagColor, api } from '@/utils';
import Modal from './Modal.vue';

const toast = useToast();
const props = defineProps({
    item: {
        type: Object,
        required: true
    }
});
const emit = defineEmits(["getData"]);
const id = ref(0);
const name = ref("");
const url = ref("");
const tag = ref("");
const status = ref("");
const isOpen = defineModel();
const issuesId = ref(undefined);
// webs 新增的三个可维护字段：对应 Issue 编号、站长邮箱、连续自动巡查失败次数。
// 都是可空列，留空即表示「没有 / 不设置」。
const issue = ref("");
const email = ref("");
const refail = ref("");

watch(isOpen, (opened) => {
    if (!opened) return;

    const val = props.item;
    id.value = val.id;
    name.value = val.name;
    url.value = val.url;
    tag.value = val.tag;
    status.value = val.status;

    issuesId.value = undefined;

    // 三个新字段从站点数据回填；null 统一显示为空串，便于直接编辑。
    issue.value = val.issue ?? "";
    email.value = val.email ?? "";
    refail.value = val.refail ?? "";
});


const { t } = useI18n({
    messages: {
        zh: {
            websiteName: "网站名称",
            websiteNamePlaceholder: "请输入网站名称",
            websiteLink: "网站链接",
            websiteLinkPlaceholder: "请输入网站链接",
            status: "状态",
            submit: "提交",
            cancel: "取消",
            spinner: "更新中...",
            tag: "TAG",
            tagPlaceholder: "请输入TAG",
            editItem: "编辑网站",
            run: "正常 (RUN)",
            lost: "网址存活，但无开往徽标 (LOST)",
            error: "网址异常 (ERROR)",
            timeout: "连接超时 (TIMEOUT)",
            wait: "等待处理 (WAIT)",
            selectTag: "点击添加TAG",
            updateSuccess: "更新成功",
            importFromIssue: "从 Issue 导入",
            importSuccess: "从 Issue (#{issue}) 成功导入站点 {id} 的新信息~",
            importFailed: "未找到和站点 {id} 相关的“信息变更”Issue",
            issue: "对应 Issue 编号",
            issuePlaceholder: "该站对应的 Issue 编号；留空表示站长不走 Issue 渠道",
            email: "站长邮箱",
            emailPlaceholder: "留空表示不设置",
            refail: "连续巡查失败次数",
            refailPlaceholder: "留空表示不设置"
        },
        en: {
            websiteName: "Website Name",
            websiteNamePlaceholder: "Enter website name",
            websiteLink: "Website Link",
            websiteLinkPlaceholder: "Enter website link",
            status: "Status",
            submit: "Submit",
            cancel: "Cancel",
            spinner: "Updating...",
            tag: "TAG",
            tagPlaceholder: "Enter TAG",
            editItem: "Edit Item",
            run: "OK (RUN)",
            lost: "Site is alive, but no badge (LOST)",
            error: "Site is abnormal (ERROR)",
            timeout: "Connection timeout (TIMEOUT)",
            wait: "Waiting for processing (WAIT)",
            selectTag: "Click to add TAG",
            updateSuccess: "Update successfully",
            importFromIssue: "Import from Issue",
            importSuccess: "Successfully imported new data for site {id} from Issue #{issue}~",
            importFailed: "No 'Information Change' Issue related to site {id} found",
            issue: "Linked Issue ID",
            issuePlaceholder: "The Issue this site links to; leave empty if the owner does not use Issue",
            email: "Owner Email",
            emailPlaceholder: "Leave empty for none",
            refail: "Consecutive Check Failures",
            refailPlaceholder: "Leave empty for none"
        }
    }
});

const issuesApi = async () => {
    const timestamp = new Date().getTime();
    const res = await fetch("https://api.github.com/repos/travellings-link/travellings/issues?labels=申请变更信息&_t=" + timestamp);
    return await res.json();
}

const loadingIssues = ref(false);


const importFromIssue = async () => {
    loadingIssues.value = true;
    const issues = await issuesApi();
    loadingIssues.value = false;
    let found = false;
    // 循环变量不能叫 issue：会遮蔽同名的 ref，导致导入的编号写不进字段
    for (const entry of issues) {
        const issueData = entry.body.split("\n");
        const issueId = parseInt(issueData[6]);
        if (issueId === id.value) {
            const issueDataName = issueData[14];
            if (issueDataName != "_No response_") {
                name.value = issueDataName;
            }
            
            const issueDataUrl = issueData[18];
            if (issueDataUrl != "_No response_") {
                url.value = issueDataUrl;
            }

            found = true;
            issuesId.value = entry.number;
            // 从 Issue 导入时把编号落进 issue 字段：这正是申请 Issue 本身，
            // 不记下来就又要靠人去翻。
            issue.value = entry.number;
            toast.success(t('importSuccess', {
                issue: entry.number,
                id: id.value
            }));
            break;
        }
    }
    if (!found) {
        toast.error(t('importFailed', { id: id.value }));
    }
}

const loading = ref(false);

const tagList = computed(() => {
    return tag.value.split(",");
});

const addTag = newTag => {
    tag.value = tag.value + "," + newTag;
};

const tagSelList = computed(() => {
    const tags = [];
    for (let tag in tagColor) {
        if (tagList.value.includes(tag)) {
            continue;
        }
        const color = tagColor[tag];
        tags.push({ tag, color });
    }
    return tags;
});

const submit = async () => {
    loading.value = true;
    const res = await api("/action/edit", "POST", toast, {
        id: id.value,
        name: name.value,
        link: url.value,
        tag: tag.value,
        status: status.value,
        issuesId: issuesId.value,
        // 留空表示清空该列；未改动时原样回传，避免被误清
        issue: issue.value === "" ? null : issue.value,
        email: email.value === "" ? null : email.value,
        refail: refail.value === "" ? null : refail.value
    });
    loading.value = false;
    if (res) {
        isOpen.value = false;
        emit("getData");
        toast.success(t('updateSuccess'));
    }
}


</script>

<template>
    <Modal v-model="isOpen">
        <h4 class="modal-title">{{ t('editItem') }} <span class="badge badge-secondary">ID: <span> {{ id
                    }}</span></span></h4>

        <div class="mt-3">
            <label for="websiteName">{{ t('websiteName') }}:</label>
            <input type="text" class="form-control mb-3" id="websiteName" v-model="name"
                :placeholder="t('websiteNamePlaceholder')">
            <label for="websiteLink">{{ t('websiteLink') }}:</label>
            <input type="url" class="form-control mb-3" v-model="url" :placeholder="t('websiteLinkPlaceholder')">
            <div class="row">
                <div class="col-6">
                    <label for="status">{{ t('status') }}:</label>
                    <select class="form-control mb-3" v-model="status">
                        <option value="RUN">{{ t('run') }}</option>
                        <option value="LOST">{{ t('lost') }}</option>
                        <option value="ERROR">{{ t('error') }}</option>
                        <option value="TIMEOUT">{{ t('timeout') }}</option>
                        <option value="WAIT">{{ t('wait') }}</option>
                        <option value="400">400 Bad Request</option>
                        <option value="403">403 Forbidden</option>
                        <option value="404">404 Not Found</option>
                        <option value="405">405 Method Not Allowed</option>
                        <option value="418">418 I'm a teapot</option>
                        <option value="429">429 Too Many Requests</option>
                        <option value="500">500 Internal Server Error</option>
                        <option value="501">501 Not Implemented</option>
                        <option value="502">502 Bad Gateway</option>
                        <option value="503">503 Service Unavailable</option>
                        <option value="504">504 Gateway Timeout</option>
                    </select>
                </div>
                <div class="col-6">
                    <label for="tag">TAG:</label>
                    <input type="text" class="form-control mb-3" v-model="tag" :placeholder="t('tagPlaceholder')"
                        value="go">
                </div>
            </div>
            <div class="row">
                <div class="col-6">
                    <label for="issue">{{ t('issue') }}:</label>
                    <input type="number" min="1" class="form-control mb-3" id="issue" v-model="issue"
                        :placeholder="t('issuePlaceholder')">
                </div>
                <div class="col-6">
                    <label for="refail">{{ t('refail') }}:</label>
                    <input type="number" min="0" class="form-control mb-3" id="refail" v-model="refail"
                        :placeholder="t('refailPlaceholder')">
                </div>
            </div>
            <label for="email">{{ t('email') }}:</label>
            <input type="email" class="form-control mb-3" id="email" v-model="email" :placeholder="t('emailPlaceholder')">
            <div id="tagSel" class="mb-3">
                {{ t('selectTag') }}:
                <TransitionGroup name="tag-list">
                    <span v-for="tag in tagSelList" :key="tag.tag" class="tags">
                        <span :class="`badge badge-${tag.color}`" @click="addTag(tag.tag)">{{ tag.tag }}</span>&nbsp;
                    </span>
                </TransitionGroup>
            </div>
        </div>
        <button class="btn btn-primary" @click="submit" :disabled="loading">
            <span class="spinner-border spinner-border-sm" v-if="loading"></span>
            {{ t('submit') }}
        </button>
        <button type="button" class="btn btn-secondary" @click="isOpen = false">
            {{ t('cancel') }}
        </button>
        <button type="button" class="btn btn-info" @click="importFromIssue" :disabled="loadingIssues">
            <span class="spinner-border spinner-border-sm" v-if="loadingIssues"></span>
            {{ t('importFromIssue') }}
        </button>
    </Modal>
</template>

<style scoped>
.tags {
    display: inline-block;
}
.tag-list-enter-active,
.tag-list-leave-active,
.tag-list-move {
    transition: all 0.3s;
}
.tag-list-enter-from, .tag-list-leave-to {
    opacity: 0;
    transform: translate(50px, -50px);
}
.tag-list-leave-active {
    position: absolute;
}

</style>
