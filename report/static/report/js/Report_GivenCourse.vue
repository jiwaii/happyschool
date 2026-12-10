<template>
    <BContainer>
        <h1>Mes cours</h1>
        <div style="text-align: center; width: 200px; margin: auto; margin-bottom: 10px;">
            <BFormSelect
                v-model="selected_year"
                :options="scholar_years"
                @change="changeScolaryear"
                value-field="id"
                text-field="label"
            />
        </div>
        <BRow>
            <BCol
                id="nav-info"
                sm="2"
            >
                <div class="d-grid gap-2">
                    <BButton
                        :to="`/`"
                    >
                        Retour (Menu principale)
                    </BButton>
                </div>
            </BCol>
            <BCol id="table">
                <BTable
                    striped
                    hover
                    :items="entries"
                    :fields="btableFields"
                >
                    <template #cell(full_label)="full_label">
                        {{ full_label.item.course.short_name }}
                        {{ full_label.item.course.long_name }} -
                        {{ full_label.item.group.toUpperCase() }}
                        ({{ full_label.item.scholar_year.label }})
                    </template>
                    <template #cell(id)="id">
                        <BButton
                            variant="primary"
                            size="sm"
                            class="me-1"
                            :to="'/cotation/'+id.value"
                        >
                            Voir cotations
                        </BButton>
                    </template>
                </BTable>
            </BCol>
        </BRow>
    </BContainer>
</template>

<script>

// import { options } from "@fullcalendar/core/preact.js";
import axios from "axios";

export default {
    components: {

    },
    data: function () {
        return {
            btableFields: [
                { key: "full_label", label: "Cours enseignés" },
                { key: "id", label: "" }],
            entries: [],
            userMatricule: null,
            studentCourseEntries: [],
            scholar_years: [],
            selected_year: "",
            current_year: "",
        };
    },
    methods: {
        getCurrentLabelYear() {
            let yearNow = new Date(Date.now());
            return `${yearNow.getFullYear()}-${yearNow.getFullYear() + 1}`.toString();
        },
        getGivenCourses(scholarYear) {
            return axios.get(`/report/api/responsiblecourses/?matricule=${this.userMatricule}&courses__scholar_year__id=${scholarYear}`)
                .then((response) => {
                    if (response.data.count > 0) {
                        this.entries = response.data.results[0].courses;
                    } else {
                        this.entries = [];
                    }
                });
        },
        getUserMatricule() {
            // eslint-disable-next-line no-undef
            if (user_properties && user_properties.matricule) this.userMatricule = user_properties.matricule;
        },
        loadScholarYearList() {
            return axios.get("/core/api/scholar_year/")
                .then((response) => {
                    this.scholar_years = response.data.results;
                    // console.log(this.scholar_years);
                });
        },
        loadPage() {
            // init with current scholar year
            return axios.get(`/core/api/scholar_year/?label=${this.getCurrentLabelYear()}`)
                .then((response) => {
                    console.log(response.data.results[0]);
                    this.selected_year = response.data.results[0].id;
                    this.getGivenCourses(this.selected_year);
                });
        },
        // setDefaultSelectScholaryear(scholarYear){
        //     return axios.get(`/core/api/scholar_year/?id=${scholarYear}`)
        //         .then((response) => {
        //             this.selected_year = response.data.results[0];
        //             // console.log(this.selected_year);
        //         });
        // },
        changeScolaryear() {
            this.getGivenCourses(this.selected_year);
        },
    },
    mounted: function () {
        this.getUserMatricule();
        this.loadScholarYearList();
        this.loadPage();
    },
};

</script>
